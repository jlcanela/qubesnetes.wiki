# Goal

This wiki describes how to deploy a [Rancher Kubernetes](https://rancher.com/what-is-rancher/overview/) instance with a Debian VM running on [Qubes OS 4.0](https://www.qubes-os.org/).

# Why not using Minikube ?

You can install Minikube thanks to [Kubernetes install](https://kubernetes.io/docs/tasks/tools/install-minikube/) documentation. 
Unfortunately on Linux Minikube requires either [VirtualBox or KVM](https://kubernetes.io/docs/tasks/tools/install-minikube/):
* Virtual Box is [not compatible](https://www.virtualbox.org/ticket/12146) with Xen guest VM ;
* KVM is [not a practical option](https://groups.google.com/forum/#!topic/qubes-users/edT4hD1VX94) ;
* [VM-Driver none fails](https://github.com/kubernetes/minikube/issues/3023) and mentions Virtual Box.

# Make Docker and Kubernetes folders persistent

Follow [Qubes documentation](https://www.qubes-os.org/doc/bind-dirs/) to make the right folders persistant between VM restart:
```
sudo mkdir  /rw/config/qubes-bind-dirs.d
sudo echo "binds+=( '/var/lib/docker', '/etc/kubernetes' )" > /rw/config/qubes-bind-dirs.d/50_user.conf
```

# Install Rancher

Follow the [Rancher documentation](https://rancher.com/docs/rancher/v2.x/en/installation/single-node/)

```
docker run -d --restart=unless-stopped \
  -p 80:80 -p 443:443 \
  rancher/rancher:latest
```

To use a simple docker local configuration, once https://&ls;domain&gt; is ready create a node using "From my own existing nodes", set cluster name and click next, the Add Cluster wizard is displayed.

Choose "etcd" and "Control Plane", generate the docker command line and then create the node.

# Install Kubectl

Follow the Kubectl [install guide](https://kubernetes.io/docs/tasks/tools/install-kubectl/#install-kubectl).

Once cluster is deployed, create a ~/.kubectl/config file with the configuration and check with:
```
kubectl cluster-info
```

Congratulation ! You're ready to use k8s. 
