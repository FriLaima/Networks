# Design and Implement a VLSM Addressing Scheme – Physical Mode
## 📄Description
A VLSM addressing scheme was designed for a network using the 192.168.33.128/25 address space. The network was divided into subnets of different sizes according to the number of hosts required.
The calculated IPv4 addresses and subnet masks were assigned to the router interfaces, and connectivity between the routers was tested using the ping command.
## 📌Objectives
✔ Design a VLSM addressing scheme for an IPv4 network <br>
✔ Calculate subnet addresses and subnet masks based on host requirements <br> 
✔ Configure the router interfaces according to the addressing plan <br>
✔ Test connectivity between routers using `ping` <br>
## 🌐Network Topology
<img src="images/Topology.jpg" width="700">

## 📋Addressing Tables
<h3><b>VLSM Addressing Scheme<br></b></h3>
The 192.168.33.128/25 network provides 126 usable host addresses. A total of 6 subnets were required for the topology. <br>

| Subnet Description | Number of Hosts Needed | Network Address / CIDR | First Host Address | Broadcast Address |
|---|---:|---|---|---|
| BR1 LAN | 40 | `192.168.33.128/26` | `192.168.33.129` | `192.168.33.191` |
| BR2 LAN | 25 | `192.168.33.192/27` | `192.168.33.193` | `192.168.33.223` |
| BR2 IoT LAN | 5 | `192.168.33.224/29` | `192.168.33.225` | `192.168.33.231` |
| BR2 CCTV LAN | 4 | `192.168.33.232/29` | `192.168.33.233` | `192.168.33.239` |
| BR2 HVAC C2 LAN | 4 | `192.168.33.240/29` | `192.168.33.241` | `192.168.33.247` |
| BR1-BR2 Link | 2 | `192.168.33.248/30` | `192.168.33.249` | `192.168.33.251` |

The subnets were allocated from the largest host requirement to the smallest, which allows the available address space to be used efficiently.
<h3><b>Device Addressing Table<br></b></h3>

| Device | Interface | IP Address | Subnet Mask | Device Interface |
|---|---|---|---|---|
| BR1 | G0/0/0 | `192.168.33.249` | `255.255.255.252` | BR1-BR2 Link |
| BR1 | G0/0/1 | `192.168.33.129` | `255.255.255.192` | 40 Host LAN |
| BR2 | G0/0/0 | `192.168.33.250` | `255.255.255.252` | BR1-BR2 Link |
| BR2 | G0/0/1 | `192.168.33.193` | `255.255.255.224` | 25 Host LAN |

## ⚙️Router BR-2 configuration

```
BR2(config)#interface g0/0/0
BR2(config-if)#ip add 192.168.33.250 255.255.255.252
BR2(config-if)#description BR1-BR2 Link
BR2(config-if)#no shut

BR2(config-if)#exit
BR2(config)#interface g0/0/1
BR2(config-if)#ip add 192.168.33.193 255.255.255.224
BR2(config-if)#description Connected to S2
BR2(config-if)#no shut

BR2(config-if)#exit
BR2(config)#end
```

## 🧪Testing
Connectivity between the routers was tested using the `ping` command.
<h3><b>From BR1, ping G0/0/0 interface on BR2<br></b></h3>
<img src="images/BR-1 Ping.jpg" width="700">

<h3><b>From BR2, ping G0/0/0 interface on BR1<br></b></h3>
<img src="images/BR-2 Ping.jpg" width="700">

<br>Successful pings confirmed connectivity between the two routers.

## 📚What I Learned
<b>During this lab I practiced:</b><br>
➜ How to design a VLSM addressing scheme <br>
➜ How to calculate subnet sizes based on host requirements <br>
➜ How to divide an IPv4 network into subnets of different sizes 
