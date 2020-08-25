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