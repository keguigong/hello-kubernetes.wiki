official documents https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/

1. Install `kubeadm`

You must disable swap in order for the kubelet to work properly

```sh
sudo swapoff -a
```

You will install these packages on all of your machines:
* `kubeadm`: the command to bootstrap the cluster.
* `kubelet`: the component that runs on all of the machines in your cluster and does things like starting pods and containers.
* `kubectl`: the command line util to talk to your cluster.

`kubeadm` will not install or manage `kubelet` or `kubectl` for you, so you will need to ensure they match the version of the Kubernetes control plane you want kubeadm to install for you.

```sh
cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-\$basearch
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
exclude=kubelet kubeadm kubectl
EOF

# Set SELinux in permissive mode (effectively disabling it)
sudo setenforce 0
sudo sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config

sudo yum install -y kubelet kubeadm kubectl --disableexcludes=kubernetes

sudo systemctl enable --now kubelet
```

Use Aliyun source

```sh
cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://mirrors.aliyun.com/kubernetes/yum/repos/kubernetes-el7-x86_64
enabeld=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://mirrors.aliyun.com/kubernetes/yum/doc/yum-key.gpg https://mirrors.aliyun.com/kubernetes/yum/doc/rpm-package-key.gpg
EOF
```

3. Init with sepcifying a registry

Use `--image-repository` flag when run `sudo kubeadm init` command

```sh
# Aliyun as registry
sudo kubeadm init --image-repository="registry.aliyuncs.com/k8sxio"

# or
sudo kubeadm init --image-repository="registry.cn-hangzhou.aliyuncs.com/google_containers"

# hub.docker.com/aiotceo as registry
sudo kubeadm init --image-repository="aiotceo"
```

2. Init master node

Check your connection with gcr.io and pull images

```sh
kubeadm config images pull

W0821 23:43:04.003297   83666 configset.go:202] WARNING: kubeadm cannot validate component configs for API groups [kubelet.config.k8s.io kubeproxy.config.k8s.io]
failed to pull image "k8s.gcr.io/kube-apiserver:v1.18.8": output: Error response from daemon: Get https://k8s.gcr.io/v2/: net/http: request canceled while waiting for connection (Client.Timeout exceeded while awaiting headers)
, error: exit status 1
To see the stack trace of this error execute with --v=5 or higher
```

Then you may encounter an error, which shows that your connection is timeout, you may download images from hub.docker.com and tag them with corresponding image names.

```sh
docker pull aiotceo/kube-apiserver:v1.18.8
docker pull aiotceo/kube-controller-manager:v1.17.11
docker pull aiotceo/kube-scheduler:v1.17.11
docker pull aiotceo/pause:3.3
docker pull aiotceo/coredns:1.7.0
docker pull aiotceo/etcd:3.4.9
```

Tag docker hub images

```sh
docker tag aiotceo/kube-apiserver:v1.18.8 k8s.gcr.io/kube-apiserver:v1.18.8
docker tag aiotceo/kube-controller-manager:v1.17.11 k8s.gcr.io/kube-controller-manager:v1.17.11
docker tag aiotceo/kube-scheduler:v1.17.11 k8s.gcr.io/kube-scheduler:v1.17.11
docker tag aiotceo/pause:3.3 k8s.gcr.io/pause:3.3
docker tag aiotceo/coredns:1.7.0 k8s.gcr.io/coredns:1.7.0
```
Check the tagged images

```sh
docker images

REPOSITORY                           TAG                 IMAGE ID            CREATED             SIZE
aiotceo/kube-apiserver               v1.18.8             92d040a0dca7        7 days ago          173MB
k8s.gcr.io/kube-apiserver            v1.18.8             92d040a0dca7        7 days ago          173MB
aiotceo/kube-controller-manager      v1.17.11            36886392f316        8 days ago          161MB
k8s.gcr.io/kube-controller-manager   v1.17.11            36886392f316        8 days ago          161MB
aiotceo/kube-scheduler               v1.17.11            3677cf4d966f        8 days ago          94.5MB
k8s.gcr.io/kube-scheduler            v1.17.11            3677cf4d966f        8 days ago          94.5MB
aiotceo/coredns                      1.7.0               bfe3a36ebd25        2 months ago        45.2MB
k8s.gcr.io/coredns                   1.7.0               bfe3a36ebd25        2 months ago        45.2MB
aiotceo/pause                        3.3                 0184c1613d92        3 months ago        683kB
k8s.gcr.io/pause                     3.3                 0184c1613d92        3 months ago        683kB
```

Then run 

```sh
sudo kubeadm init
```