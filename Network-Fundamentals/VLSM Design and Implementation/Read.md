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


The subnets were allocated from the largest host requirement to the smallest, which allows the available address space to be used efficiently.
<h3><b>Device Addressing Table<br></b></h3>


## ⚙️Router BR-2 configuration
<img src="images/BR-2.jpg" width="700">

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
