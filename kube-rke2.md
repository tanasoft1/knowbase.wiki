```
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
