
## Kube VIP Daemon set for rke2


### ENV var тохируулах
Эрхээр орно.
```sh
sudo su
```
Ip хаяг тохируулах

```sh
export VIP=192.168.2.80
```

Network тохируулга 

ens160-ийг `ip a` command-аар харж болно.

```sh
export INTERFACE=ens160
```

```sh
KVVERSION=$(curl -sL https://api.github.com/repos/kube-vip/kube-vip/releases | jq -r ".[0].name")
```

эсвэл [releases](https://github.com/kube-vip/kube-vip/releases) хараад тохируулж болно.

```sh
export KVVERSION=v0.7.0
```

### Install

rke2 manifests тохиргоо дотор kube vip yaml хуулах
```sh
curl -s https://kube-vip.io/manifests/rbac.yaml > /var/lib/rancher/rke2/server/manifests/kube-vip-rbac.yaml
```
kube vip alias тохиргоо
```sh
alias kube-vip="ctr image pull ghcr.io/kube-vip/kube-vip:$KVVERSION; ctr run --rm --net-host ghcr.io/kube-vip/kube-vip:$KVVERSION vip /kube-vip"
```
Тохиргооны дагуу асаах

```sh
kube-vip manifest daemonset \
    --arp \
    --interface $INTERFACE \
    --address $VIP \
    --controlplane \
    --leaderElection \
    --taint \
    --services \
    --inCluster | tee /var/lib/rancher/rke2/server/manifests/kube-vip.yaml
```

### Check

Pod ажиллаж байгааг шалгах
```sh
k get po -n kube-system | grep kube-vip
```
VIP шалгах
```sh
ping 192.168.2.80
```

* [gitlab](https://gitlab.com/monachus/channel/-/tree/master/resources/2021-09-07-ha-rke2-kube-vip-rancher)
* [video](https://www.youtube.com/watch?v=QqSgiezqMAA)
* [kube vip daemon](https://kube-vip.io/docs/installation/daemonset/#kube-vip-as-ha-load-balancer-or-both)