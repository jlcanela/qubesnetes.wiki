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
sudo cat <<EOF > /rw/config/qubes-bind-dirs.d/50_user.conf
binds+=( '/var/lib/docker' )
binds+=( '/var/lib/kubelet' )
binds+=( '/var/lib/rancher' )
binds+=( '/etc/kubernetes' ) 
EOF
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
user@dev ~ % kubectl cluster-info
Kubernetes master is running at https://localhost/k8s/clusters/c-79mtd
KubeDNS is running at https://localhost/k8s/clusters/c-79mtd/api/v1/proxy/namespaces/kube-system/services/kube-dns
```

Congratulation ! You're ready to use k8s. 

# Reference

https://fr.slideshare.net/gn00023040/all-the-troubles-you-get-into-when-setting-up-a-production-ready-kubernetes-cluster
https://www.slideshare.net/gn00023040/a-million-ways-of-deploying-a-kubernetes-cluster

# Clean all docker configuration

```
docker ps -q | xargs -n 1 docker stop && docker ps -aq | xargs -n 1 docker rm && docker images -q | xargs -n 1 docker rmi && docker volume ls -q | xargs -n 1 docker volume rm
sudo rm -rf /etc/kubernetes/*
```
