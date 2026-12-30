# image-build-multus-dynamic-networks-controller

This repo builds hardened, statically-linked Go binaries from
[k8snetworkplumbingwg/multus-dynamic-networks-controller](https://github.com/k8snetworkplumbingwg/multus-dynamic-networks-controller) 
and packages them in a minimal scratch image.

The resulting image is published to [rancher/hardened-multus-dynamic-networks-controller](https://hub.docker.com/r/rancher/hardened-multus-dynamic-networks-controller).

Binaries are compiled against [`rancher/hardened-build-base`](https://github.com/rancher/image-build-base),
using the Go native FIPS 140-3 cryptographic module snapshot `v1.26.0`.

## Build

```sh
TAG=v0.3.9 make
```