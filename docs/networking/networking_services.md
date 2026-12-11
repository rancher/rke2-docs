---
title: Networking Services
---

This page explains how CoreDNS and the Nginx-Ingress controller work within RKE2.

Refer to the [Basic Network Options](basic_network_options.md) page for details on Canal configuration options, or how to set up your own CNI.

For information on which ports need to be opened for RKE2, refer to the [Installation Requirements](../install/requirements.md).

## CoreDNS

CoreDNS is deployed by default when starting the server. To disable, run each server with `disable: rke2-coredns` option in your configuration file.

If you don't install CoreDNS, you will need to install a cluster DNS provider yourself.

CoreDNS is deployed with the [autoscaler](https://github.com/kubernetes-incubator/cluster-proportional-autoscaler) by default. To disable it or change its config, use the [HelmChartConfig](../add-ons/helm.md#customizing-packaged-components-with-helmchartconfig) resource.

### NodeLocal DNSCache

[NodeLocal DNSCache](https://kubernetes.io/docs/tasks/administer-cluster/nodelocaldns/) improves the performance by running a dns caching agent on each node. To activate this feature, apply the following HelmChartConfig:

```yaml
---
apiVersion: helm.cattle.io/v1
kind: HelmChartConfig
metadata:
  name: rke2-coredns
  namespace: kube-system
spec:
  valuesContent: |-
    nodelocal:
      enabled: true
```
The helm controller will redeploy coredns with the new config. Please be aware that nodelocal modifies the iptables of the node to intercept DNS traffic. Therefore, activating and then deactivating this feature without redeploying, will cause the DNS service to stop working.

:::warning
`kube-proxy` in IPVS mode is officially [deprecated](https://kubernetes.io/blog/2025/12/17/kubernetes-v1-35-release/#deprecation-of-ipvs-mode-in-kube-proxy) starting in Kubernetes v1.35. While it remains functional in v1.35, it is scheduled for removal in a future release.
:::

Note that NodeLocal DNSCache must be deployed in ipvs mode if kube-proxy is using that mode. To deploy it in this mode, apply the following HelmChartConfig:

```yaml
---
apiVersion: helm.cattle.io/v1
kind: HelmChartConfig
metadata:
  name: rke2-coredns
  namespace: kube-system
spec:
  valuesContent: |-
    nodelocal:
      enabled: true
      ipvs: true
```

When using kube-proxy in IPVS mode, all nodes must be configured to use the node-local address for cluster DNS, instead of the in-cluster service endpoint. Note that this setting will only take effect after a restart of the RKE2 service and all running pods.

```yaml
kubelet-arg:
    - "cluster-dns=169.254.20.10"

```

#### Customizing the NodeLocal DNS Corefile

:::info Version Gate
This feature is available starting from the September 2026 releases: v1.34.12+rke2r1, v1.35.9+rke2r1, v1.36.5+rke2r1 and v1.37.1+rke2r1.
:::

:::warning
Using this feature can break DNS resolution in your rke2 cluster. Please be aware that we only test and support the default Corefile. If you customize it, you are responsible for making sure that the resulting configuration is correct.
:::

The Corefile used by the NodeLocal DNS cache is generated from four zones: `cluster` (your cluster domain), `reverse` (`in-addr.arpa`), `ipv6Reverse` (`ip6.arpa`) and `catchAll` (`.`). You can customize it at three increasing levels of control through the `nodelocal.corefile` values.

:::note
The `bind` and `health` directives are always managed by RKE2 based on the `use_cilium_lrp` setting and cannot be overridden. The `prometheus :9253`, `errors`, `reload` and `loop` directives are also fixed. When using a full `override` together with `use_cilium_lrp: true`, you are responsible for making the `bind`/`health` directives match the DaemonSet networking mode.
:::

<Tabs>
<TabItem value="level1" label="Level 1 — customPlugins">

Add extra CoreDNS plugins to one or more zones. Plugins are appended after the `forward` directive and before `prometheus`. Each entry requires a `name` and accepts optional `parameters` and `configBlock` fields.

```yaml
---
apiVersion: helm.cattle.io/v1
kind: HelmChartConfig
metadata:
  name: rke2-coredns
  namespace: kube-system
spec:
  valuesContent: |-
    nodelocal:
      enabled: true
      corefile:
        customPlugins:
          cluster:
            - name: log
            - name: rewrite
              configBlock: |
                name example.com internal.local
          catchAll:
            - name: log
```

</TabItem>
<TabItem value="level2" label="Level 2 — pluginOverrides">

Replace the `cache` or `forward` plugin configuration for a given zone. Each entry accepts `parameters` (inline) and/or `configBlock` (braced block).

```yaml
---
apiVersion: helm.cattle.io/v1
kind: HelmChartConfig
metadata:
  name: rke2-coredns
  namespace: kube-system
spec:
  valuesContent: |-
    nodelocal:
      enabled: true
      corefile:
        pluginOverrides:
          cache:
            cluster:
              configBlock: |
                success 9984 60
                denial 9984 20
                prefetch 10 60s 30%
                serve_stale 5s
                size 10000
            reverse:
              parameters: "60"
          forward:
            catchAll:
              parameters: ". 8.8.8.8 8.8.4.4"
```

</TabItem>
<TabItem value="level3" label="Level 3 — override">

Provide a complete Corefile verbatim. When `override` is set, all other `corefile` fields are ignored and you own the full config, including `bind`/`health` correctness.

```yaml
---
apiVersion: helm.cattle.io/v1
kind: HelmChartConfig
metadata:
  name: rke2-coredns
  namespace: kube-system
spec:
  valuesContent: |-
    nodelocal:
      enabled: true
      corefile:
        override: |
          cluster.local:53 {
            errors
            cache 30
            bind 169.254.20.10
            forward . 10.43.0.10
          }
```

</TabItem>
</Tabs>

### NodeLocal DNS Cache with Cilium in kube-proxy replacement mode
This feature is available starting from versions v1.28.13+rke2r1, v1.29.8+rke2r1 and v1.30.4+rke2r1.

If your choice of CNI is [Cilium in kube-proxy replacement mode](https://docs.rke2.io/networking/basic_network_options#install-a-cni-plugin) and you wish to use NodeLocal DNS Cache, you need to configure Cilium to use a [Local Redirect Policy (LRP)](https://docs.cilium.io/en/v1.15/network/kubernetes/local-redirect-policy/#node-local-dns-cache) to route the DNS traffic to your NodeLocal cache. This is because in this mode, Cilium eBPF routing bypasses iptables rules so nodelocal cannot configure them to route the DNS traffic towards itself.

This is done in 2 steps:
1. Activate the Local Redirect Policy feature in Cilium by setting the `localRedirectPolicy` flag to true in the Cilium HelmChartConfig.
  This would look like this:
  ```yaml
  ---
  # /var/lib/rancher/rke2/server/manifests/rke2-cilium-config.yaml
  ---
  apiVersion: helm.cattle.io/v1
  kind: HelmChartConfig
  metadata:
    name: rke2-cilium
    namespace: kube-system
  spec:
    valuesContent: |-
      kubeProxyReplacement: true
      k8sServiceHost: <KUBE_API_SERVER_IP>
      k8sServicePort: <KUBE_API_SERVER_PORT>
      localRedirectPolicy: true

  ```
2. Configure the `rke2-coredns` chart to setup its LRP by applying the following HelmChartConfig:
  ```yaml
  ---
  apiVersion: helm.cattle.io/v1
  kind: HelmChartConfig
  metadata:
    name: rke2-coredns
    namespace: kube-system
  spec:
    valuesContent: |-
      nodelocal:
        enabled: true
        use_cilium_lrp: true
  ```


## Ingress Controller

<Tabs>
<TabItem value="ingress-nginx">

:::warning ingress-nginx EOL
[ingress-nginx went EOL](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/) in March 2026. No new images or fixes are expected. Please switch to Traefik using [our migration guide](../reference/ingress_migration.md) or become a [Rancher Prime user](https://www.suse.com/products/rancher/) for an extended support period. 

In v1.36, RKE2 still includes ingress-nginx but with a deprecated status. In v1.37, ingress-nginx is removed and unavailable for new clusters; existing clusters may operate in "dual-ingress" mode with both [ingress-nginx and Traefik](https://docs.rke2.io/reference/ingress_migration#2-update-rke2-configuration) or switch entirely to Traefik.

Starting in v1.38, `ingress-nginx` is removed entirely and Traefik is the default ingress controller. Existing clusters still using `ingress-nginx` will fail upon upgrade to v1.38 and must migrate to Traefik prior to upgrading. 
:::

[ingress-nginx](https://github.com/kubernetes/ingress-nginx) is an Ingress controller powered by NGINX that uses a ConfigMap to store the NGINX configuration.

`ingress-nginx` is deployed by default when starting the server. Ports 80 and 443 will be bound by the ingress controller in its default configuration, making these unusable for HostPort or NodePort services in the cluster.

:::info Version Gate
In RKE2 v1.36, Traefik is deployed by default. To deploy ingress-nginx use `ingress-controller: ingress-nginx`.
::: 

Configuration options can be specified by creating a [HelmChartConfig manifest](../add-ons/helm.md#customizing-packaged-components-with-helmchartconfig) to customize the `rke2-ingress-nginx` HelmChart values. For example, a HelmChartConfig at `/var/lib/rancher/rke2/server/manifests/rke2-ingress-nginx-config.yaml` with the following contents sets `use-forwarded-headers` to `"true"` in the ConfigMap storing the NGINX config:
```yaml
# /var/lib/rancher/rke2/server/manifests/rke2-ingress-nginx-config.yaml
---
apiVersion: helm.cattle.io/v1
kind: HelmChartConfig
metadata:
  name: rke2-ingress-nginx
  namespace: kube-system
spec:
  valuesContent: |-
    controller:
      config:
        use-forwarded-headers: "true"
```
For more information, refer to the official [ingress-nginx Helm configuration parameters](https://github.com/rancher/rke2-charts/tree/main/charts/rke2-ingress-nginx) (select the chart version packaged with your RKE2 release).

</TabItem>
<TabItem value="traefik" default>

[traefik](https://doc.traefik.io/traefik/) is a modern HTTP reverse proxy and load balancer made to deploy microservices with ease. It simplifies networking complexity while designing, deploying, and running applications.

To use traefik, start each server with the `ingress-controller: traefik` option in your configuration file.

:::info Version Gate
Starting with RKE2 v1.36 Traefik is deployed by default
::: 

Configuration options can be specified by creating a [HelmChartConfig manifest](../add-ons/helm.md#customizing-packaged-components-with-helmchartconfig) to customize the `rke2-traefik` HelmChart values. For example, a HelmChartConfig at `/var/lib/rancher/rke2/server/manifests/rke2-traefik-config.yaml` with the following contents changes the log level to "DEBUG":

```yaml
# /var/lib/rancher/rke2/server/manifests/rke2-traefik-config.yaml
---
apiVersion: helm.cattle.io/v1
kind: HelmChartConfig
metadata:
  name: rke2-traefik
  namespace: kube-system
spec:
  valuesContent: |-
    logs:
      general:
        level: "DEBUG"
```
To see all configurable options, visit the chart's [values.yaml](https://github.com/rancher/rke2-charts/tree/main/charts/rke2-traefik) (select the chart version packaged with your RKE2 release).

</TabItem>
</Tabs>

To disable the ingress controller, start each server with the `ingress-controller: none` option in your configuration file.

### Gateway API

Gateway API is a family of Kubernetes resources that provide dynamic infrastructure provisioning and advanced traffic routing. While the traditional Ingress API is still supported (and not planned to be deprecated), the Gateway API provides a more expressive, role-oriented, and extensible way to manage service exposure.

The Gateway API CRDs define the API resources; a Gateway API implementation is also required to use them.

<Tabs groupId="GatewayAPI">
<TabItem value="RKE2 v1.37+" default>

The stable Gateway API CRDs are installed by the standalone `rke2-gateway-api-crd` chart, independently of the ingress controller.

To disable the bundled CRDs, configure every server with the following in `/etc/rancher/rke2/config.yaml`:

```yaml
disable:
  - rke2-gateway-api-crd
```

Disabling a packaged component uninstalls its chart. Removing a CRD also deletes its custom resources, so plan for CRD ownership and existing Gateway API resources before disabling the chart.

To additionally install the experimental CRDs, create this HelmChartConfig:

```yaml
# /var/lib/rancher/rke2/server/manifests/rke2-gateway-api-crd-config.yaml
---
apiVersion: helm.cattle.io/v1
kind: HelmChartConfig
metadata:
  name: rke2-gateway-api-crd
  namespace: kube-system
spec:
  valuesContent: |-
    experimental:
      enabled: true
```

</TabItem>
<TabItem value="RKE2 v1.36 and earlier">

The Traefik CRD chart installs the stable Gateway API CRDs when Traefik is deployed. The transition to the standalone chart on upgrade to v1.37 is designed to preserve and transfer ownership of existing CRDs. For details, see the [Architectural Decision Record](https://github.com/rancher/rke2/blob/master/docs/adrs/011-bundle-gatewayAPI.md#standalone-gateway-api-crd-management).

:::warning Gateway API resources
Prior to the April 2026 releases (v1.33.11+rke2r1, v1.34.7+rke2r1 and v1.35.4+rke2r1), Gateway API CRDs are removed if traefik is disabled after previously having been enabled. When using an affected release, avoid disabling traefik or uninstalling the traefik-crds AddOn if your cluster contains Gateway API resources that you do not want removed.
:::

To use experimental Gateway API resources, install the experimental CRDs separately. For example, for Gateway API v1.4, install the [v1.4 experimental-install.yaml](https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.4.0/experimental-install.yaml) from the official [Gateway API releases](https://github.com/kubernetes-sigs/gateway-api/releases/tag/v1.4.0).

</TabItem>
</Tabs>

To use Traefik as the Gateway API implementation, enable its provider with the following HelmChartConfig:

```yaml
# /var/lib/rancher/rke2/server/manifests/rke2-traefik-config.yaml
---
apiVersion: helm.cattle.io/v1
kind: HelmChartConfig
metadata:
  name: rke2-traefik
  namespace: kube-system
spec:
  valuesContent: |-
    providers:
      kubernetesGateway:
        enabled: true
```
* Traefik v3.7.x is compatible with [Gateway API v1.5](https://gateway-api.sigs.k8s.io/reference/1.5/spec/).
* Traefik v3.6.x is compatible with [Gateway API v1.4](https://gateway-api.sigs.k8s.io/reference/1.4/spec/).

:::note TCPRoute and UDPRoute
Whilst RKE2 include the standard v1 TCPRoute and UDPRoute CRDs, these are not currently supported by Traefik. Support for TCPRoute will be introduced in Traefik v3.8, whilst support for UDPRoute is currently unscheduled upstream, per [Traefik GitHub Issue #12322](https://github.com/traefik/traefik/issues/12322).
:::

:::warning
To use experimental Gateway API resources with Traefik, also set `providers.kubernetesGateway.experimentalChannel=true` in the `rke2-traefik` HelmChartConfig.
:::

## Service Load Balancer

Kubernetes Services can be of type LoadBalancer but it requires an external load balancer controller to implement things correctly and for example, provide the external-ip. RKE2 can optionally deploy a load balancer controller known as [ServiceLB](https://github.com/k3s-io/klipper-lb) that uses available host ports. For more information, please read the following [link](https://docs.k3s.io/networking/networking-services#service-load-balancer).

:::tip
When looking at the K3s documentation, use the label `svccontroller.rke2.cattle.io` instead of `svccontroller.k3s.cattle.io` where applicable.
:::

To enable serviceLB, use the flag `--enable-servicelb` when deploying RKE2.

## Deploying an External Cloud Controller Manager

RKE2 ships an embedded Cloud Controller Manager (CCM) that:

- Hosts the [ServiceLB](#service-load-balancer) LoadBalancer controller (when enabled with `--enable-servicelb`).
- Clears the `node.cloudprovider.kubernetes.io/uninitialized` taint.
- Sets node address fields from flags such as `--node-ip` and `--node-external-ip`.

To run a cloud provider's own CCM instead (AWS, Azure, GCP, OpenStack, and so on):

1. Start every RKE2 server with `--disable-cloud-controller` so the embedded CCM is not scheduled.
2. Deploy the external CCM before nodes are expected to become fully schedulable. Prefer an RKE2 [`HelmChart`](../add-ons/helm.md) with `spec.bootstrap: true` so the chart is applied early enough in cluster bootstrap (the same pattern used for other bootstrap-critical components).
3. Configure the CCM for your cloud according to the provider's documentation. Node addresses and provider IDs then come from the cloud instance metadata APIs rather than the RKE2 flag values.

:::info Version Gate
Starting with the October 2026 releases (v1.36.6+rke2r1 and v1.37.2+rke2r1), when `cloud-provider-name` is set to `external`, the embedded CCM is disabled automatically and `disable-cloud-controller: true` is no longer needed.
:::

:::note
If you disable the built-in CCM without deploying and correctly configuring an external substitute, nodes can remain tainted with `node.cloudprovider.kubernetes.io/uninitialized` and stay unschedulable. Do not set kubelet `cloud-provider=external` unless an external CCM is actually running and able to clear that taint.
:::
