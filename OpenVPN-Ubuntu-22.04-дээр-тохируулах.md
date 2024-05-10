1.  ### OpenVPN суулгах
```
sudo apt-get install openvpn
```
2.  ### client.conf, openvpncredentials.txt гэсэн файлуудыг
```
/etc/openvpn 
```
дотор хуулна. openvpncredentials.txt энэ файл дотор xyp - аас өгсөн нэр болон нууц үгийг бичиж өгнө.
```
{vpnusername}
{vpnpassword}
```

3.  ### client.conf тохируулах
```
sudo vim /etc/openvpn/client.conf
```
дотор
```
auth-user-pass openvpncredentials.txt
```
гэсэн мөрийг бичиж өгнө.

4.  ### etc/hosts тохируулах
```
sudo vim /etc/hosts
```
энэ файл дотор 
```
10.12.0.12 xyp.gov.mn
```
энэ мөрийг нэмж өгнө.

5.  ### OpenVPN systemctl - ээр асаах
Өмнөх тохиргоонуудыг хийсэн бол
```
sudo systemctl start openvpn@client
```
энэ коммандаар ажиллуулна.

Амжилттай ажилласан бол 

```
sudo systemctl status openvpn@client
```
коммандыг ажиллуулахад

`Mar 22 05:46:23 tworker1 ovpn-client[18636]: SIGUSR1[soft,ping-restart] received, process restarting`
`Mar 22 05:46:28 tworker1 ovpn-client[18636]: TCP/UDP: Preserving recently used remote address: [AF_INET]203.26.189.102:1195`
`Mar 22 05:46:28 tworker1 ovpn-client[18636]: UDPv4 link local (bound): [AF_INET][undef]:1194`
`Mar 22 05:46:28 tworker1 ovpn-client[18636]: UDPv4 link remote: [AF_INET]203.26.189.102:1195`
`Mar 22 05:46:29 tworker1 ovpn-client[18636]: [Xyp-Server-Cert] Peer Connection Initiated with [AF_INET]203.26.189.102:1195`
`Mar 22 05:46:32 tworker1 ovpn-client[18636]: Options error: option 'route' cannot be used in this context ([PUSH-OPTIONS])`
`Mar 22 05:46:32 tworker1 ovpn-client[18636]: Options error: option 'route' cannot be used in this context ([PUSH-OPTIONS])`
`Mar 22 05:46:32 tworker1 ovpn-client[18636]: Options error: option 'redirect-gateway' cannot be used in this context ([PUSH-OPTIONS])`
`Mar 22 05:46:32 tworker1 ovpn-client[18636]: Preserving previous TUN/TAP instance: tun0`
`Mar 22 05:46:32 tworker1 ovpn-client[18636]: Initialization Sequence Completed`

ингэж гарч ирж байвал амжилттай холбогдсон.

Мөн 
```
ping xyp.gov.mn
```
хийхэд амжилттай болох ёстой.
