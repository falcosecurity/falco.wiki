# FALCO DOCUMENTATION HAS MOVED
**The [new home](https://falco.org/docs) for Falco Documentation can be found on the [main Falco site](https://falco.org/docs).**

**This page can be found at https://falco.org/docs/installation/**

# Introduction

The installation steps for Minikube aren't any different than other K8s Environment. See our [K8s Installation Instructions](../blob/dev/integrations/k8s-using-daemonset/README.md) for details.

### Notes on Kernel Modules

A part of falco's installation involves compiling a kernel module that allows it to see the stream of system calls on the machine where falco runs. The kernel module is built using DKMS and relies on the kernel headers  being installed for the running kernel. If the dkms step fails, as a fallback the installation script will try to download pre-built kernel modules from `https://s3.amazonaws.com/download.draios.com`.

When running minikube with the default `--driver` arguments, minikube creates a VM that runs the various K8s services and a container framework to run pods, etc. Generally, it's not possible to build kernel modules directly on the minikube VM, as the vm doesn't include the kernel-headers for the running kernel.

To address this, starting with falco 0.13.1 we prebuild kernel modules for the last 10 minikube versions and make them available at `https://s3.amazonaws.com/download.draios.com`. This allows the fallback step to succeed with a loadable kernel module.

Going forward we'll continue to support the most recent 10 minikube versions with each new falco release. We also keep previously built kernel modules around for download, so we will continue to have limited historical support as well.