Official documents https://docs.docker.com/engine/install/centos/

1. Add Aliyun source

```sh
sudo yum-config-manager --add-repo http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
```

Then `docker-ce.repo` will appear in `/etc/yum.repos.d/`

2. Install Docker

Install docker and its dependencies

```sh
sudo yum install docker-ce docker-ce-cli containerd.io
```

3. Change Docker registry

Docker use docker hub as default registry, to change default resgistry to Netease's

```sh
# /etc/docker/daemon.json
{ 
    "registry-mirrors": ["https://hub-mirror.c.163.com"] 
}
```

4. Manage Docker as a non-root user

Official documents https://docs.docker.com/engine/install/linux-postinstall/

By default, docker runs as root, if you don’t want to preface the docker command with sudo, create a Unix group called docker and add users to it. Check if there is a docker group in `/etc/group`

```sh
cat /etc/group | grep docker
```
If not, create a user group named docker

```sh
sudo groupadd docker
```
Then add your user to `docker` group

```sh
sudo usermod -aG docker $USER
```
Log out and log back in so that your group membership is re-evaluated

5. Start docker and start as system booted

```sh
sudo systemctl start docker
sudo systemctl enable --now docker
```
