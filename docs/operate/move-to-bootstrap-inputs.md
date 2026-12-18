# Move clusters and node pools to bootstrap inputs

An NVIDIA Kubernetes Engine (NVKE) workload cluster's control plane or node pool that selects a [deprecated node release](node-releases.md) keeps it until you change it. This page describes how to move one to bootstrap inputs: an `ipxeScript`, and optionally `bootstrapFiles`, `preBootstrapCommands` and `postBootstrapCommands`, sent directly in the cluster or node pool.

## Before you begin

- You have written the bootstrap inputs, as described in [Use the image for workload-cluster nodes](build-node-images.md#use-the-image-for-workload-cluster-nodes).
- You know which release is in use. `controlPlaneConfig.nico.release` in `nvkectl get clusters <WORKLOAD_CLUSTER> -o yaml` names the control plane's `ClusterRelease`, and `nico.release` in `nvkectl get nodepools <POOL_NAME> --cluster <WORKLOAD_CLUSTER> -o yaml` names a pool's `NodePoolRelease`.
- You know what the release's user data does on first boot. To print it, run `nvkectl get clusterreleases <RELEASE_NAME> -o yaml` for the control plane, or `nvkectl get nodepoolreleases <RELEASE_NAME> -o yaml` for a node pool, and read `spec.machineInit.userDataTemplate`. With API authentication on, these commands fail, because they read the management cluster's Kubernetes API; use `kubectl --kubeconfig <CLUSTER_NAME>.kubeconfig get clusterreleases <RELEASE_NAME> -o yaml` or `get nodepoolreleases` instead.
- If the release's `MachineImage` installs Ubuntu from the installer ISO, with `autoinstall`, its iPXE script does not work with bootstrap inputs. Write an `ipxeScript` that boots a prebuilt image such as the reference QCOW2, as described in [Configure nodes to boot from the image](build-node-images.md#configure-nodes-to-boot-from-the-image).
- You have rewritten that user data as bootstrap inputs. NVKE sends only files and commands from bootstrap inputs, and fills in no values:
  - Write every template value out, such as `{{ .CNIImagePackage }}` as `nvke-cni-ovn-images-<CNI_VERSION>`.
  - Turn other cloud-init sections, such as `users`, `packages` or `apt`, into `bootstrapFiles` and commands.
  - Leave out `{{ .Files }}` and the SPIRE files, such as `/etc/nke/spire.env` and `/etc/nke/trust-bundle.pem`. NVKE adds the `nvke-agent` and SPIRE files itself, as listed in [What NVKE adds to the user data](build-node-images.md#what-nvke-adds-to-the-user-data).
  - Expect no login account from `{{ .Username }}` and `{{ .HashedPassword }}`, and no Teleport values.

## Move a node pool

1. Write `pool-inputs.yaml`. Clear `release` and set `ipxeScript` in the same request:

   ```yaml
   nico:
     release: ""
     ipxeScript: |
       <IPXE_SCRIPT>
     preBootstrapCommands:
       - DEBIAN_FRONTEND=noninteractive apt-get install -y nvke-kubeadm-distro-<K8S_VERSION>
       - DEBIAN_FRONTEND=noninteractive apt-get install -y nvke-cni-ovn-images-<CNI_VERSION> nvke-cni-ovn-charts-<CNI_VERSION>
   ```

   `<IPXE_SCRIPT>` is your validated iPXE script, starting with `#!ipxe`. The second command installs OVN-Kubernetes, the default. For a cluster with `cniPlugin: calico`, install `nvke-cni-calico-images-<CNI_VERSION> nvke-cni-calico-manifests-<CNI_VERSION>` instead; with `cniPlugin: none`, leave it out. Add the `bootstrapFiles`, `preBootstrapCommands` and `postBootstrapCommands` you rewrote from the release to the same `nico` object.

2. Apply the patch.

   ```bash
   nvkectl patch nodepool <POOL_NAME> --cluster <WORKLOAD_CLUSTER> --patch-file pool-inputs.yaml
   ```

   Nodes created after the change boot from the inputs. Existing nodes keep their release until they are replaced, as described in [Control automatic node replacement](../workload-clusters/node-pools.md#control-automatic-node-replacement).

## Move the control plane

The move rolls out the control plane, which by default requires an API endpoint (`controlPlaneConfig.loadBalancer.kubeVIP` or `controlPlaneConfig.loadBalancer.external`).

1. Let NVKE replace control-plane nodes, adding each new node before it removes an old one, as in [Upgrade the control plane](../workload-clusters/upgrade.md#upgrade-the-control-plane). Without `enableCPNodeRecycling`, nodes that need replacing are reported as pending and wait for you.

   ```bash
   nvkectl patch cluster <WORKLOAD_CLUSTER> --patch '{enableCPNodeRecycling: true, controlPlaneConfig: {maxSurge: 1}}'
   ```

2. Write `cp-inputs.yaml` with the control plane's inputs:

   ```yaml
   controlPlaneConfig:
     nico:
       release: ""
       ipxeScript: |
         <IPXE_SCRIPT>
       preBootstrapCommands:
         - DEBIAN_FRONTEND=noninteractive apt-get install -y nvke-kubeadm-distro-<K8S_VERSION>
         - DEBIAN_FRONTEND=noninteractive apt-get install -y nvke-cni-ovn-images-<CNI_VERSION> nvke-cni-ovn-charts-<CNI_VERSION>
   ```

   Add the `bootstrapFiles`, `preBootstrapCommands` and `postBootstrapCommands` you rewrote from the release to the same `nico` object.

3. Apply the patch.

   ```bash
   nvkectl patch cluster <WORKLOAD_CLUSTER> --patch-file cp-inputs.yaml
   ```

## Verify

In `nvkectl get nodepools <POOL_NAME> --cluster <WORKLOAD_CLUSTER> -o yaml`, or `controlPlaneConfig` in `nvkectl get clusters <WORKLOAD_CLUSTER> -o yaml`, `nico.release` is not set and `nico.ipxeScript` is set.

For the control plane, wait until `STATUS` in `nvkectl get clusters <WORKLOAD_CLUSTER>` is `Provisioned` again. For a node pool, nodes boot from the inputs only when they are added or replaced. Check that they reach `Ready` in `kubectl --kubeconfig <WORKLOAD_CLUSTER>.kubeconfig get nodes`, with the kubeconfig from [Get the admin kubeconfig](../workload-clusters/access.md#get-the-admin-kubeconfig).

## Return to a release

The API rejects clearing `release` without `ipxeScript`. To return to a release, send `release` with `ipxeScript: ""`, and `[]` for each of `bootstrapFiles`, `preBootstrapCommands` and `postBootstrapCommands` that is set.

## Next steps

[Manage node pools](../workload-clusters/node-pools.md) to change a pool's bootstrap inputs later.
