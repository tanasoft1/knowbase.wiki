# Cluster setup

## All nodes

### 1. Add hosts all nodes

```bash
sudo hostnamectl set-hostname "master1" && exec bash
sudo hostnamectl set-hostname "worker1" && exec bash
```

### 2. Write hosts

```bash
sudo tee -a /etc/hosts > /dev/null <<EOT
192.168.2.81 master1
192.168.2.82 worker1
192.168.2.83 worker2
EOT
```

### 3. Get join token

```bash
sudo cat /var/lib/rancher/rke2/server/node-token
```
# config for kubectl

### 1. Copy config and link kubectl

```bash
mkdir -p ~/.kube && sudo cp /etc/rancher/rke2/rke2.yaml ~/.kube/config && sudo chown ubuntu:ubuntu ~/.kube/config && sudo ln -s /var/lib/rancher/rke2/bin/kubectl /usr/local/bin/kubectl
```

### 2. Kubectl autocomplete

```bash
echo "source <(kubectl completion bash)" >> ~/.bashrc
echo "alias k=kubectl" >> ~/.bashrc
source ~/.bashrc
complete -o default -F __start_kubectl k
```





# fibo
 
# Cluster setup

## All nodes

### 1. Update OS

```bash
sudo systemctl stop ufw && sudo systemctl disable ufw && sudo apt update -y && sudo apt install nfs-common -y && sudo apt upgrade -y && sudo apt autoremove -y

sudo apt update -y && sudo apt -y full-upgrade && sudo apt autoremove -y && [ -f /var/run/reboot-required ] && sudo reboot -f
```

### 2. Add hosts all nodes

```bash
sudo hostnamectl set-hostname "master1" && exec bash
sudo hostnamectl set-hostname "worker1" && exec bash
```

### 3. Write hosts

```bash
sudo tee -a /etc/hosts > /dev/null <<EOT
10.10.1.174 master1.fibo.gardener master1
10.10.2.222 worker1.fibo.gardener worker1
10.10.0.227 worker2.fibo.gardener worker2
10.10.1.65  worker3.fibo.gardener worker3
10.10.0.52  worker4.fibo.gardener worker4
EOT
```

## Setup masters

### 1. Install RKE2 Server

```bash
curl -sfL https://get.rke2.io/ | sudo INSTALL_RKE2_TYPE="server" sh -
```

### 2. Create the first master rke2 config

```bash
sudo mkdir -p /etc/rancher/rke2/ && sudo tee /etc/rancher/rke2/config.yaml > /dev/null <<EOT
disable: rke2-ingress-nginx
disable-cloud-controller: true
tls-san:
  - master1.fibo.gardener
  - master1
  - 10.10.1.174
  - 103.153.141.154
EOT
```

### 3. Enable and start the first master rke2-server service

```bash
sudo systemctl enable rke2-server.service && sudo systemctl start rke2-server.service
```

### 4. Get join token

```bash
sudo cat /var/lib/rancher/rke2/server/node-token
```

### 5. Create other master rke2 config file

```bash
sudo mkdir -p /etc/rancher/rke2/ && sudo tee /etc/rancher/rke2/config.yaml > /dev/null <<EOT
server: https://cluster.app.platform:9345/
token: $TOKEN
disable: rke2-ingress-nginx
disable-cloud-controller: true
tls-san:
  - cluster.app.platform
  - master2.app.platform
  - master2
  - 172.16.20.132
  - 172.16.20.102
EOT
```

### 6. Agian enable and start other master rke2-server service

```bash
sudo systemctl enable rke2-server.service && sudo systemctl start rke2-server.service
```

### 7. Copy config and link kubectl

```bash
mkdir -p ~/.kube && sudo cp /etc/rancher/rke2/rke2.yaml ~/.kube/config && sudo chown ubuntu:ubuntu ~/.kube/config && sudo ln -s /var/lib/rancher/rke2/bin/kubectl /usr/local/bin/kubectl
```

### 8. Kubectl autocomplete

```bash
echo "source <(kubectl completion bash)" >> ~/.bashrc
echo "alias k=kubectl" >> ~/.bashrc
source ~/.bashrc
complete -o default -F __start_kubectl k
```

## Setup workers

### 1. Install RKE2 Agent

```bash
curl -sfL https://get.rke2.io/ | sudo INSTALL_RKE2_TYPE="agent" sh -
```

### 2. Create worker rke2 config file

```bash
sudo mkdir -p /etc/rancher/rke2/ && sudo tee /etc/rancher/rke2/config.yaml > /dev/null <<EOT
server: https://master1.fibo.gardener:9345/
token: K100ea3eb43b12713c79d80c1aa52b9d10c18f73e5c4346dfc633029ffd718ae2bd::server:fe3e34f8e884275e0f8545b93122ebbf
EOT
```

### 3. Enable and start rke2-agent service

```bash
sudo systemctl enable rke2-agent.service && sudo systemctl start rke2-agent.service
```




