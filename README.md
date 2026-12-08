# SR-IOV CNI Charm

[SR-IOV CNI plugin][sriov-cni] enables the configuration and usage of
SR-IOV VFs in Kubernetes.

This charm, when deployed to a Kubernetes cloud, will create a DaemonSet that
installs the SR-IOV CNI plugin on every Kubernetes node in the cluster.

This charm is a component of Charmed Kubernetes. For full information,
please visit the [official Charmed Kubernetes docs](https://ubuntu.com/kubernetes/docs/cni-sriov).

[sriov-cni]: https://github.com/k8snetworkplumbingwg/sriov-cni

## Bundled releases

The charm bundles SR-IOV CNI v2.6.3, v2.7.0, v2.8.1, v2.9.0 and v2.10.0.
Select one with the `release` configuration; when unset, the version in
`upstream/sriov-cni/version` (v2.10.0) is deployed.

To regenerate bundled releases from upstream (requires PyYAML):

```bash
python3 upstream/update.py --version v2.7.0 v2.8.1 v2.9.0 v2.10.0
python3 upstream/update.py --check --version v2.7.0 v2.8.1 v2.9.0 v2.10.0
```

The updater keeps the existing DaemonSet name and amd64 node selector so an
upgrade replaces the installer in place.

## Development

### Building the charm

This charm can be built locally using [charmcraft][]

```
charmcraft pack
```

### Testing

Deploy Charmed Kubernetes with storage support.

Add k8s to Juju controller:

```
juju scp kubernetes-master/0:config ~/.kube/config
juju add-k8s my-k8s-cloud --controller $(juju switch | cut -d: -f1)
```

Create k8s model:

```
juju add-model my-k8s-model my-k8s-cloud
```

Deploy the SR-IOV Network Device Plugin:

```
juju deploy ./sriov-cni.charm
```

## Contributing

If you wish to suggest changes to the code, docs or contribute to this charm, please
see the [CONTRIBUTING.md][] page.

[contributing.md]: ./CONTRIBUTING.md
[charmcraft]: https://github.com/canonical/charmcraft/
