# Secure Network Devices
## 📄Description
In this lab, basic security settings were configured on router RTR-A and switch SW-1. The configuration included password protection, SSH remote access, login protection against brute-force attacks, and session timeouts. Unused switch ports were also disabled to reduce security risks. Finally, connectivity to the switch management interface was tested from local and remote networks.

## 📌Objectives
✔ Configure basic security settings on a router and a switch. <br> 
✔ Secure device access using passwords and SSH. <br> 
✔ Protect network devices from unauthorized access. <br>
✔ Disable unused switch ports and configure remote management. <br>

## 🌐Network Topology
<img src="images/Topology.png" width="500">

## 📋Addressing Table
| **Device** | **Interface** | **Address** | **Mask** | **Gateway** |
|---|---|---|---|---|
| **RTR-A** | G0/0/0 | `192.168.1.1` | `255.255.255.0` | N/A |
| **RTR-A** | G0/0/1 | `192.168.2.1` | `255.255.255.0` | N/A |
| **SW-1** | SVI | `192.168.1.254` | `255.255.255.0` | `192.168.1.1` |
| **PC** | NIC | `192.168.1.2` | `255.255.255.0` | `192.168.1.1` |
| **Laptop** | NIC | `192.168.1.10` | `255.255.255.0` | `192.168.1.1` |
| **Remote PC** | NIC | `192.168.2.10` | `255.255.255.0` | `192.168.2.1` |

## 🖥️PC Configuration
<h3><b>PC<br></b></h3>
<img src="images/PC.png" width="600">

<h3><b>Laptop<br></b></h3>
<img src="images/Laptop.png" width="600">

<h3><b>Remote PC<br></b></h3>
<img src="images/Remote PC.png" width="600">

## ⚙️Router and switch configuration
<h3><b>Router RTA-A<br></b></h3>

```
Router>enable
Router#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#no ip domain-lookup
Router(config)#hostname RTR-A
RTR-A(config)#security passwords min-length 10
RTR-A(config)#line console 0
RTR-A(config-line)#password @Cons1234!
RTR-A(config-line)#login
RTR-A(config-line)#exec-timeout 7 0
RTR-A(config-line)#line vty 0 4
RTR-A(config-line)#exec-timeout 7 0
RTR-A(config-line)#exit
RTR-A(config)#enable secret @Cons1234!
RTR-A(config)#banner motd #Unauthorized access prohibited#
RTR-A(config)#service password-encryption
RTR-A(config)#username NETadmin secret LogAdmin!9
RTR-A(config)#ip domain-name security.com
RTR-A(config)#crypto key generate rsa general-keys modulus 1024
The name for the keys will be: RTR-A.security.com

% The key modulus size is 1024 bits
% Generating 1024 bit RSA keys, keys will be non-exportable...[OK]
*Mar 1 7:25:34.299: %SSH-5-ENABLED: SSH 1.99 has been enabled
RTR-A(config)#line vty 0 4
RTR-A(config-line)#transport input ssh
RTR-A(config-line)#login local
RTR-A(config-line)#exit
RTR-A(config)#login block-for 45 attempts 3 within 100
RTR-A(config)#end
RTR-A#
%SYS-5-CONFIG_I: Configured from console by console

RTR-A#copy run start
Destination filename [startup-config]? 
Building configuration...
[OK]
```

<h3><b>Switch SW1<br></b></h3>

```
Switch>enable
Switch#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#hostname SW-1
SW-1(config)#interface range fastethernet 0/1, fastethernet 0/3 - 9, fastethernet 0/11 - 24, gigabitethernet 0/2
SW-1(config-if-range)#shutd

%LINK-5-CHANGED: Interface FastEthernet0/1, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/3, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/4, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/5, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/6, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/7, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/8, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/9, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/11, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/12, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/13, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/14, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/15, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/16, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/17, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/18, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/19, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/20, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/21, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/22, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/23, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/24, changed state to administratively down

%LINK-5-CHANGED: Interface GigabitEthernet0/2, changed state to administratively down
SW-1(config-if-range)#interface vlan 1
SW-1(config-if)#ip add 192.168.1.254 255.255.255.0
SW-1(config-if)#no shutd

SW-1(config-if)#
%LINK-3-UPDOWN: Interface Vlan1, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed state to up

SW-1(config-if)#exit
SW-1(config)#ip default-gateway 192.168.1.1
SW-1(config)#enable secret @Cons1234!
SW-1(config)#ip domain-name security.com
SW-1(config)#crypto key generate rsa general-keys modulus 1024
The name for the keys will be: SW-1.security.com

% The key modulus size is 1024 bits
% Generating 1024 bit RSA keys, keys will be non-exportable...[OK]
*Mar 1 7:32:2.187: %SSH-5-ENABLED: SSH 1.99 has been enabled
SW-1(config)#username METadmin secret LogAdmin!9
SW-1(config)#line vty 0 15
SW-1(config-line)#transport input ssh
SW-1(config-line)#login local
SW-1(config-line)#end
SW-1#
%SYS-5-CONFIG_I: Configured from console by console

SW-1#copy run start
Destination filename [startup-config]? 
Building configuration...
[OK]
```

## 🧪Testing
<h3><b>PC to SW-1<br></b></h3>

```
Cisco Packet Tracer PC Command Line 1.0
C:\>ping 192.168.1.254

Pinging 192.168.1.254 with 32 bytes of data:

Request timed out.
Reply from 192.168.1.254: bytes=32 time<1ms TTL=255
Reply from 192.168.1.254: bytes=32 time<1ms TTL=255
Reply from 192.168.1.254: bytes=32 time<1ms TTL=255

Ping statistics for 192.168.1.254:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 192.168.1.254

Pinging 192.168.1.254 with 32 bytes of data:

Reply from 192.168.1.254: bytes=32 time<1ms TTL=255
Reply from 192.168.1.254: bytes=32 time<1ms TTL=255
Reply from 192.168.1.254: bytes=32 time<1ms TTL=255
Reply from 192.168.1.254: bytes=32 time<1ms TTL=255

Ping statistics for 192.168.1.254:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```
<h3><b>Laptop to SW-1<br></b></h3>

```
C:\>ping 192.168.1.254

Pinging 192.168.1.254 with 32 bytes of data:

Request timed out.
Reply from 192.168.1.254: bytes=32 time<1ms TTL=255
Reply from 192.168.1.254: bytes=32 time<1ms TTL=255
Reply from 192.168.1.254: bytes=32 time<1ms TTL=255

Ping statistics for 192.168.1.254:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 192.168.1.254

Pinging 192.168.1.254 with 32 bytes of data:

Reply from 192.168.1.254: bytes=32 time<1ms TTL=255
Reply from 192.168.1.254: bytes=32 time<1ms TTL=255
Reply from 192.168.1.254: bytes=32 time<1ms TTL=255
Reply from 192.168.1.254: bytes=32 time<1ms TTL=255

Ping statistics for 192.168.1.254:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

<h3><b>Remote PC to SW-1<br></b></h3>

```
C:\>ping 192.168.1.254

Pinging 192.168.1.254 with 32 bytes of data:

Request timed out.
Request timed out.
Reply from 192.168.1.254: bytes=32 time<1ms TTL=254
Reply from 192.168.1.254: bytes=32 time<1ms TTL=254

Ping statistics for 192.168.1.254:
    Packets: Sent = 4, Received = 2, Lost = 2 (50% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 192.168.1.254

Pinging 192.168.1.254 with 32 bytes of data:

Reply from 192.168.1.254: bytes=32 time<1ms TTL=254
Reply from 192.168.1.254: bytes=32 time<1ms TTL=254
Reply from 192.168.1.254: bytes=32 time<1ms TTL=254
Reply from 192.168.1.254: bytes=32 time=4ms TTL=254

Ping statistics for 192.168.1.254:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 4ms, Average = 1ms
```

## 🛠️Troubleshooting 
The first ping requests resulted in timeouts because the devices needed to resolve MAC addresses using ARP. After the ARP process was completed, the following ping requests were successful.

## 📚What I Learned
<b>During this lab I practiced:</b><br>
➜ How to secure network devices and manage user access. <br>
➜ How to configure SSH and protect against brute-force attacks. <br>
➜ How to secure unused switch ports. <br>
➜ How to configure and verify remote access to a switch from different networks. <br>
