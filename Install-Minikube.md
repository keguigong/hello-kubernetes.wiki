Official documents https://kubernetes.io/docs/tasks/tools/install-minikube/

1. Install Minkube command line tool

```sh
brew install minikube
```

Check whether `minikube-cli` installed or not

```sh
minikube status

# or
minikube version
```
Outputs

```sh
minikube status
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured

# or
minikube version
minikube version: v1.12.2
commit: be7c19d391302656d27f1f213657d925c4e1cfc2
```

2. Start Minikube and create a cluste

```sh
minikube start
```

This command creates a virtual machine on your local Mac, inside the virtual machine, it pulls minikube images from remote servers, which hosted by Google and might not be reached from mainland China, you can pass your local Mac's proxy settings to your virtual machine

```sh
minikube start \
  --docker-env http_proxy=${http_proxy} \
  --docker-env https_proxy=${https_proxy} \
  --docker-env no_proxy=192.168.65.0/24
```

On your local Mac, you can set proxy in `.zshrc` or `.bashrc` files mannually

```sh
# ~/.zshrc

export http_proxy="http://proxy.xxx.com:8080"
export https_proxy="http://proxy.xxx.com:8080"
```

See more details at https://kubernetes.io/docs/setup/learning-environment/minikube/#starting-a-cluster.

3. Check `kubectl` status

Once installed, you can check your `kubesctl` status, including both client version and server version.

```sh
kubectl version

Client Version: version.Info{Major:"1", Minor:"18", GitVersion:"v1.18.6", GitCommit:"dff82dc0de47299ab66c83c626e08b245ab19037", GitTreeState:"clean", BuildDate:"2020-07-16T00:04:31Z", GoVersion:"go1.14.4", Compiler:"gc", Platform:"darwin/amd64"}
Server Version: version.Info{Major:"1", Minor:"18", GitVersion:"v1.18.3", GitCommit:"2e7996e3e2712684bc73f0dec0200d64eec7fe40", GitTreeState:"clean", BuildDate:"2020-05-20T12:43:34Z", GoVersion:"go1.13.9", Compiler:"gc", Platform:"linux/amd64"}
```

If Minikube does not work properly, the server version will not show.



