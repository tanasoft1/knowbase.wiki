
### Server Node буюу master тохируулах
--------------
#### 0. Pre
[HA](https://docs.rke2.io/install/ha) байхын тулд хамгийн анхны `server node` тохируулахдаа VIP-ийг (kube vip байж болно) `tls-san` дээр хийж өгнө. Мөн дараах `cluster`-луу холбогдох `node` үүдээр холбогдох `server` болон `tls-san` тохиргоо дээр `VIP` ашиглана. Kube VIP тохируулахыг `KUBE VIP for HA RKE2` хэсгээс харна уу.


hostname тохируулах master болон worker буюу бүх node дээр хийнэ.

```sh
sudo hostnamectl set-hostname "tmaster1" && exec bash
```

доорхийг бүх node дээр хийнэ.

```sh
sudo vim /etc/hosts 
```

```
192.168.2.81 tmaster1
192.168.2.83 tworker1
192.168.2.84 tworker2
192.168.2.85 tworker3
```

#### 1. Installer

sudo su эрхээр орж дараах scrip-ийг уншуулна.

```sh
curl -sfL https://get.rke2.io | sh -
```

#### 2. Enable ke2-server
Хэрвээ 2 дахь master node бол шууд асаахгүй token тохируулж байж асаана!

тохируулах бол дараах command-ыг ашиглана.

```sh
mkdir -p /etc/rancher/rke2/
vim /etc/rancher/rke2/config.yaml
```

token бол анхны ассан master-ийн gen хийсэн token байна. server бол анхны master. 


```yaml
server: https://<server>:9345
token: <token from server node>
```



```sh
systemctl enable rke2-server.service
```

#### 3. Start

```sh
systemctl start rke2-server.service
```

#### 4. Logs

```sh
journalctl -u rke2-server -f
```

#### 5. Finish

Амжилттай суусаны дараа token үүсгэсэн байх болно.

```sh
cat /var/lib/rancher/rke2/server/node-token
```

Дээрх command-аар харж болно. Энэ token ашиглаж бусад master болон worker node-үүд холбогдоно.

`kubectl`, `crictl`, `ctr` эдгээд command-ууд суусан байх боловч defualt path дээр тохируулагдаагүй байна

тохируулахдаа дараах command-уудыг ашиглана

```sh
mkdir -p ~/.kube && sudo cp /etc/rancher/rke2/rke2.yaml ~/.kube/config && sudo chown ubuntu:ubuntu ~/.kube/config && sudo ln -s /var/lib/rancher/rke2/bin/kubectl /usr/local/bin/kubectl
```

```sh
echo "source <(kubectl completion bash)" >> ~/.bashrc
echo "alias k=kubectl" >> ~/.bashrc
source ~/.bashrc
complete -o default -F __start_kubectl k
```

### Worker Node буюу worker тохируулах



#### 1. Installer

sudo su эрхээр орж дараах scrip-ийг уншуулна.

```sh
curl -sfL https://get.rke2.io | INSTALL_RKE2_TYPE="agent" sh -
```

#### 2. Enable rke2-agent 

```sh
systemctl enable rke2-agent.service
```

#### 3. Configure rke2-agent 

```sh
mkdir -p /etc/rancher/rke2/
vim /etc/rancher/rke2/config.yaml
```

```yaml
server: https://<server>:9345
token: <token from server node>
```

#### 4. Start 

```sh
systemctl start rke2-agent.service
```

### Version songoj suulgah

```sh
curl -sfL https://get.rke2.io/ | sudo INSTALL_RKE2_TYPE="agent" INSTALL_RKE2_VERSION="v1.27.10+rke2r1" sh -
```
```sh
sudo mkdir -p /etc/rancher/rke2/ && sudo tee /etc/rancher/rke2/config.yaml > /dev/null <<EOT
server: https://pmaster:9345/
token: K1041e3c1728a9c5e0134f239af05072ac5bcff2acf71308e11dfe0424d8db36979::server:a048a1442f409690c45e61fd32b3e0fc
EOT
```

### Node ustgaad dahij join hiihed node password reject aldaa garval
https://exploit.cz/solved-failed-to-configure-agent-node-password-rejected-duplicate-hostname-or-contents-rke2-k3s/

```sh
kubectl -n kube-system delete secrets <agent-node-name>.node-password.rke2
```
