## Version Info
Driver Version:     0.0.1
CSI spec version:   1.1.0

Supported version of CSI in Kubernetes:
[Kubernetes	CSI Spec Compatibility](https://kubernetes-csi.github.io/docs/#kubernetes-releases)

Supported Features in each Kubernetes Release:
[Kubernetes CSI Change Log](https://kubernetes-csi.github.io/docs/kubernetes-changelog.html#features-1)

## Supported Kubernetes Versions
* Minimum Kubernetes Version 1.13
* Block Volume Feature requires Kubernetes 1.14 or higher

## Usage
NVMesh CSI driver is compatible with any Container Orchestration (CO) system that support the CSI spec.
The deployment of CSI drivers is not covered in the spec, and so each CO might have a different way of deploying, registering and configuring the driver.