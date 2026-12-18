# Upgrade a workload cluster's Kubernetes version

Upgrade an NVIDIA Kubernetes Engine (NVKE) workload cluster's control plane, then each worker node pool, within the [Kubernetes version skew policy](https://kubernetes.io/releases/version-skew-policy/). The API rejects a pool version with a newer minor or major version than the control plane, and any pool version change while the control plane upgrades.

## Before you begin

- The cluster meets the upgrade rows of [Supported platforms and versions](../overview/supported-platforms.md).

## Upgrade the control plane

1. Let NVKE replace control-plane nodes, adding each new node before it removes an old one.

   ```bash
   nvkectl patch cluster <WORKLOAD_CLUSTER> --patch '{enableCPNodeRecycling: true, controlPlaneConfig: {maxSurge: 1}}'
   ```

   A control plane with one node needs `maxSurge: 1`: NVKE removes a control-plane node only while at least two are healthy.

2. Set the target version, and the control plane's install command for it, in `upgrade.yaml`. The new nodes install the Kubernetes package that `preBootstrapCommands` names, so change both in one patch.

   ```yaml
   controlPlaneKubernetesVersion: "<K8S_VERSION>"
   controlPlaneConfig:
     nico:
       preBootstrapCommands:
         - DEBIAN_FRONTEND=noninteractive apt-get install -y nvke-kubeadm-distro-<K8S_VERSION>
         - DEBIAN_FRONTEND=noninteractive apt-get install -y nvke-cni-ovn-images-<CNI_VERSION> nvke-cni-ovn-charts-<CNI_VERSION>
   ```

   `<CNI_VERSION>` is the cluster's `cniVersion`, such as `2.4.2`. The second command installs OVN-Kubernetes, the default. For a cluster with `cniPlugin: calico`, install `nvke-cni-calico-images-<CNI_VERSION> nvke-cni-calico-manifests-<CNI_VERSION>` instead; with `cniPlugin: none`, leave it out. The list replaces the stored one, so include every command the control plane runs. The node image must stage `<K8S_VERSION>`.

   ```bash
   nvkectl patch cluster <WORKLOAD_CLUSTER> --patch-file upgrade.yaml
   ```

   If the control plane still selects a [deprecated node release](../operate/node-releases.md), the API rejects `preBootstrapCommands`: send only the version, with `nvkectl patch cluster <WORKLOAD_CLUSTER> --patch 'controlPlaneKubernetesVersion: "<K8S_VERSION>"'`, or first [move it to bootstrap inputs](../operate/move-to-bootstrap-inputs.md).

   Send one version change. Until `STATUS` shows `Upgrading`, a second one is checked against the new target, not the running version, and replaces it.

3. Wait until `STATUS` in `nvkectl get clusters <WORKLOAD_CLUSTER>` is `Provisioned` again and every control-plane node shows `v<K8S_VERSION>` in `kubectl --kubeconfig <WORKLOAD_CLUSTER>.kubeconfig get nodes`, with the kubeconfig from [Get the admin kubeconfig](access.md#get-the-admin-kubeconfig).

> **Warning:** On a control plane with one node, the Kubernetes API can be unavailable briefly at the end of the upgrade, while kubeadm upgrades the add-ons.

## Upgrade a worker node pool

`<API_URL>` and the API token are described in [Manage node pools](node-pools.md). Upgrade the control plane first: the API rejects a pool version with a newer minor or major version than the control plane. An older version is accepted, so the same request rolls a pool back.

1. Set the pool's version and its install command for that version, and let NVKE add one new node. With `maxSurge: 0`, the default, the change adds no node.

   ```bash
   curl -X PATCH "<API_URL>/api/nodePools/<NODE_POOL_ID>" \
     -H 'Content-Type: application/json' \
     -d '{"kubernetesVersion": "<K8S_VERSION>", "maxSurge": 1, "nico": {"preBootstrapCommands": [
           "DEBIAN_FRONTEND=noninteractive apt-get install -y nvke-kubeadm-distro-<K8S_VERSION>",
           "DEBIAN_FRONTEND=noninteractive apt-get install -y nvke-cni-ovn-images-<CNI_VERSION> nvke-cni-ovn-charts-<CNI_VERSION>"]}}'
   ```

   NVKE applies the version and the commands to the same new nodes. The list replaces the pool's list, so include every command the pool runs. `nvkectl patch nodepool` cannot change the version.

   If the pool still selects a [deprecated node release](../operate/node-releases.md), the API rejects `preBootstrapCommands`: leave out `nico`, or first [move the pool to bootstrap inputs](../operate/move-to-bootstrap-inputs.md).

2. Replace the old nodes one at a time, as described in [Control automatic node replacement](node-pools.md#control-automatic-node-replacement). Delete an old node only after the new one is `Ready` on the new version.
