### Welcome to the hello-kubernetes wiki!

***
![kubernetes_logo](https://kubernetes.io/images/nav_logo2.svg)

***

### Firewall command

1. Add a port

```sh
sudo firewall-cmd --zone=public --permanent --add-port=6443/tcp
```

2. Remove a port

```sh
sudo firewall-cmd --zone=public --permanent --remove-port=6443/tcp
```

3. List open ports

```sh
sudo firewall-cmd --list-ports
```

4. Reload firewall

```sh
sudo firewall-cmd --reload
```

