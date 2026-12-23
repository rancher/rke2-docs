---
title: Audit Logs
---

## Overview

Kube-apiserver audit logs record the requests made to the Kubernetes API server. They give administrators visibility into the following areas:

* **Security monitoring:** Detect unauthorized access or privilege escalation.
* **Troubleshooting:** Track down the source of configuration changes or failed deployments.
* **Compliance:** Ensure audit trails are in place for regulatory requirements.
:::note 
If running in CIS Hardened Mode (`profile: cis`) auditing is configured automatically. For more details, see [hardening guide](./hardening_guide.md#api-server-audit-configuration)
:::
## Enable kube-apiserver audit logging

Complete the following steps on every RKE2 server node.

### 1. Create an audit policy

An audit policy controls which actions are logged and the level of detail for each one. The policy is stored in a YAML file that the kube-apiserver reads. Create it at `/etc/rancher/rke2/audit-policy.yaml`.

Sample audit policy:

```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
  # Do not log the RequestReceived stage to minimize noise
  - level: None
    stages:
      - RequestReceived

  # Do not log trivial system chatter
  - level: None
    users: ["system:kube-proxy", "system:kube-controller-manager", "system:kube-scheduler"]

  # Log request and response for RBAC modifications
  - level: RequestResponse
    resources:
      - group: "rbac.authorization.k8s.io"
        resources: ["clusterroles", "clusterrolebindings", "roles", "rolebindings"]

  # Log Secrets and ConfigMaps at the Metadata level to avoid exposing sensitive payloads
  - level: Metadata
    resources:
      - group: ""
        resources: ["secrets", "configmaps"]

  # Catch-all rule for everything else
  - level: Metadata
```

Rules are evaluated in order, and the first rule that matches an event sets its audit level.

:::note
If RKE2 was started with the `profile` flag, it creates a default policy at this same path that logs nothing. Replace its contents with your policy.
:::

### 2. Configure kube-apiserver

Add the following to `/etc/rancher/rke2/config.yaml`:

```yaml
kube-apiserver-arg:
  - "audit-policy-file=/etc/rancher/rke2/audit-policy.yaml"
  - "audit-log-path=/var/lib/rancher/rke2/server/logs/audit.log"
  - "audit-log-maxage=30"
  - "audit-log-maxbackup=10"
  - "audit-log-maxsize=100"
  - "audit-log-format=json"
```

### 3. Create the log directory

```shell
mkdir -p /var/lib/rancher/rke2/server/logs
```

### 4. Restart rke2-server

```shell
systemctl restart rke2-server
```

### 5. Verify the audit log

Confirm that the API server writes structured (JSON) audit entries:

```shell
tail -f /var/lib/rancher/rke2/server/logs/audit.log
```

In another terminal, run a request that the policy logs, such as `kubectl get secrets -A`, and confirm that a new entry appears in the log.
