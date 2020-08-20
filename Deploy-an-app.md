Official doduments https://kubernetes.io/docs/tutorials/kubernetes-basics/deploy-app/deploy-intro/

1. Check `kubectl` status

Check that kubectl is configured to talk to your cluster, by running the command

```
kubectl version
```

2. Deploy app

We need to provide the deployment name and app image location (include the full repository url for images hosted outside Docker hub).

```sh
kubectl create deployment kubernetes-bootcamp --image=gcr.io/google-samples/kubernetes-bootcamp:v1
```

To list all deployments

```sh
kubectl get deployments

NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
kubernetes-bootcamp   1/1     1            1           5m7s
```
