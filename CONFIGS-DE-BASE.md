# Situation CML

<img  alt="image" src="https://github.com/user-attachments/assets/fe1e2238-7bfe-47aa-ae2f-d8f78998c068" />


# RT-01

```bash
en
conf t
hostname RT-1
ip domain-name formation.lab

line console 0
 logging synchronous
 exit

int g0/1
 description WAN
 ip add dhcp
 ip nat outside
 no shut
 exit

int g0/0
 description LAN
 ip add 10.1.0.254 255.255.255.0
 ip nat inside
 no shut
 exit

ip access-list standard ACL_NAT
 permit 10.1.0.0 0.0.0.255
 exit

ip nat inside source list ACL_NAT interface g0/1 overload

ip dhcp pool POOL_LAN
 network 10.1.0.0 255.255.255.0
 dns-server 1.1.1.1
 default-router 10.1.0.254
 exit

ip dhcp excluded-address 10.1.0.1 10.1.0.50
ip dhcp excluded-address 10.1.0.100 10.1.0.254

end
wr
```

# SW-01

```bash
en
conf t
hostname SW-1
ip domain-name formation.lab

line console 0
 logging synchronous
 exit

int vlan 1
 ip address 10.1.0.241 255.255.255.0
 no shut
 exit

ip default-gateway 10.1.0.254

end
wr
```

# PC_IT & RED

voir `/etc/netplan/*.yaml`

