# Troubleshooting Challenge
## 📄Description
In this lab, several network configuration issues were identified and corrected. The troubleshooting process included checking subnet masks and IP addresses on network devices, correcting interface configurations, and enabling remote access to the router using SSH. After making the changes, connectivity between the IT, Marketing, and R&D networks, as well as access to the external web server, was tested using the `ping` command.

## 📌Objectives
✔ Troubleshoot common issues in a LAN. <br>
✔ Configure remote access using SSH. <br>
✔ Verify connectivity between different networks. <br>

## 🌐Network Topology
<img src="image/Topology.png" width="600">

## 📋 Addressing Table

| Device | Interface | IPv4 Address / Prefix | IPv4 Default Gateway | IPv6 Address / Prefix | IPv6 Default Gateway |
|---|---|---|---|---|---|
| R1 | G0/0 | 172.16.1.62/26 | — | 2001:DB8:CAFE::1/64<br>FE80::1 | — |
| R1 | G0/1 | 172.16.1.126/26 | — | 2001:DB8:CAFE:1::1/64<br>FE80::1 | — |
| R1 | G0/2 | 172.16.1.254/25 | — | 2001:DB8:CAFE:2::1/64<br>FE80::1 | — |
| R1 | S0/0/1 | 10.0.0.2/30 | — | 2001:DB8:2::1/64<br>FE80::1 | — |
| Main | S0/0/0 | 209.165.200.226/30 | — | 2001:DB8:1::1/64<br>FE80::2 | — |
| Main | S0/0/1 | 10.0.0.1/30 | — | 2001:DB8:2::2/64<br>FE80::2 | — |
| S1 | VLAN 1 | 172.16.1.61/26 | 172.16.1.62 | — | — |
| S2 | VLAN 1 | 172.16.1.125/26 | 172.16.1.126 | — | — |
| S3 | VLAN 1 | 172.16.1.253/25 | 172.16.1.254 | — | — |
| IT | NIC | 172.16.1.1/26 | 172.16.1.62 | 2001:DB8:CAFE::2/64<br>FE80::2 | FE80::1 |
| Marketing | NIC | 172.16.1.65/26 | 172.16.1.126 | 2001:DB8:CAFE:1::2/64<br>FE80::2 | FE80::1 |
| R&D | NIC | 172.16.1.129/25 | 172.16.1.254 | 2001:DB8:CAFE:2::2/64<br>FE80::2 | FE80::1 |
| Web | NIC | 64.100.0.3/29 | 64.100.0.1 | 2001:DB8:ACAD::3/64<br>FE80::2 | FE80::1 |

## 🔍 Troubleshooting Process
### 1. Incorrect Subnet Mask on S2

The VLAN 1 interface on switch S2 had an incorrect subnet mask. The network uses a `/26` prefix, so the correct subnet mask is `255.255.255.192`, not `255.255.255.224`.

**Original configuration:**

```text
interface Vlan1
 ip address 172.16.1.125 255.255.255.224
```

**Corrected configuration:**

```text
S2(config)#interface vlan 1
S2(config-if)#ip address 172.16.1.125 255.255.255.192
```

### 2. Incorrect IP Address on R1 (GigabitEthernet0/1)

The GigabitEthernet0/1 interface on router R1 had an incorrect IP address. The address was changed from `192.168.1.126` to `172.16.1.126`. The subnet mask was already correct.

**Original configuration:**

```text
interface GigabitEthernet0/1
 ip address 192.168.1.126 255.255.255.192
```

**Corrected configuration:**

```text
R1(config)#interface gigabitethernet 0/1
R1(config-if)#ip address 172.16.1.126 255.255.255.192
```

## ⚙️ Configuration Changes
### SSH Configuration on R1

Remote access to router R1 was configured using SSH. A local administrator account was created, and the VTY lines were configured to allow SSH connections.

```text
R1(config)#username Admin1 privilege 15 secret Admin1pa55
R1(config)#line vty 0 15
*Mar 1 7:22:46.883: %SSH-5-ENABLED: SSH 1.99 has been enabled
R1(config-line)#login local
R1(config-line)#transport input ssh
```

## 🧪 Testing
After configuring SSH, I successfully established a remote connection to router R1 using the local administrator account.
<img src="image/SSH.png" width="600">

Connectivity was tested between the IT, Marketing, and R&D networks, as well as to the external web server (`64.100.0.3`).

### Ping from IT to Marketing (172.16.1.65)

```text
C:\>ping 172.16.1.65

Pinging 172.16.1.65 with 32 bytes of data:

Request timed out.
Reply from 172.16.1.65: bytes=32 time<1ms TTL=127
Reply from 172.16.1.65: bytes=32 time<1ms TTL=127
Reply from 172.16.1.65: bytes=32 time<1ms TTL=127

Ping statistics for 172.16.1.65:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

### Ping from IT to R&D (172.16.1.129)

```text
C:\>ping 172.16.1.129

Pinging 172.16.1.129 with 32 bytes of data:

Request timed out.
Reply from 172.16.1.129: bytes=32 time<1ms TTL=127
Reply from 172.16.1.129: bytes=32 time<1ms TTL=127
Reply from 172.16.1.129: bytes=32 time=5ms TTL=127

Ping statistics for 172.16.1.129:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 5ms, Average = 1ms
```

### Ping from IT to Web Server (64.100.0.3)

```text
C:\>ping 64.100.0.3

Pinging 64.100.0.3 with 32 bytes of data:

Request timed out.
Reply from 64.100.0.3: bytes=32 time=3ms TTL=125
Reply from 64.100.0.3: bytes=32 time=8ms TTL=125
Reply from 64.100.0.3: bytes=32 time=6ms TTL=125

Ping statistics for 64.100.0.3:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 3ms, Maximum = 8ms, Average = 5ms
```

### Ping from Marketing to IT (172.16.1.1)

```text
C:\>ping 172.16.1.1

Pinging 172.16.1.1 with 32 bytes of data:

Reply from 172.16.1.1: bytes=32 time<1ms TTL=127
Reply from 172.16.1.1: bytes=32 time<1ms TTL=127
Reply from 172.16.1.1: bytes=32 time<1ms TTL=127
Reply from 172.16.1.1: bytes=32 time<1ms TTL=127

Ping statistics for 172.16.1.1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

### Ping from Marketing to R&D (172.16.1.129)

```text
C:\>ping 172.16.1.129

Pinging 172.16.1.129 with 32 bytes of data:

Reply from 172.16.1.129: bytes=32 time<1ms TTL=127
Reply from 172.16.1.129: bytes=32 time<1ms TTL=127
Reply from 172.16.1.129: bytes=32 time<1ms TTL=127
Reply from 172.16.1.129: bytes=32 time<1ms TTL=127

Ping statistics for 172.16.1.129:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

### Ping from Marketing to Web Server (64.100.0.3)

```text
C:\>ping 64.100.0.3

Pinging 64.100.0.3 with 32 bytes of data:

Reply from 64.100.0.3: bytes=32 time=25ms TTL=125
Reply from 64.100.0.3: bytes=32 time=11ms TTL=125
Reply from 64.100.0.3: bytes=32 time=14ms TTL=125
Reply from 64.100.0.3: bytes=32 time=9ms TTL=125

Ping statistics for 64.100.0.3:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 9ms, Maximum = 25ms, Average = 14ms
```

### Ping from R&D to Marketing (172.16.1.1)

```text
C:\>ping 172.16.1.1

Pinging 172.16.1.1 with 32 bytes of data:

Reply from 172.16.1.1: bytes=32 time<1ms TTL=127
Reply from 172.16.1.1: bytes=32 time<1ms TTL=127
Reply from 172.16.1.1: bytes=32 time<1ms TTL=127
Reply from 172.16.1.1: bytes=32 time<1ms TTL=127

Ping statistics for 172.16.1.1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

### Ping from R&D to IT (172.16.1.65)

```text
C:\>ping 172.16.1.65

Pinging 172.16.1.65 with 32 bytes of data:

Reply from 172.16.1.65: bytes=32 time<1ms TTL=127
Reply from 172.16.1.65: bytes=32 time<1ms TTL=127
Reply from 172.16.1.65: bytes=32 time<1ms TTL=127
Reply from 172.16.1.65: bytes=32 time<1ms TTL=127

Ping statistics for 172.16.1.65:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

### Ping from R&D to Web Server (64.100.0.3)

```text
C:\>ping 64.100.0.3

Pinging 64.100.0.3 with 32 bytes of data:

Reply from 64.100.0.3: bytes=32 time=14ms TTL=125
Reply from 64.100.0.3: bytes=32 time=14ms TTL=125
Reply from 64.100.0.3: bytes=32 time=14ms TTL=125
Reply from 64.100.0.3: bytes=32 time=2ms TTL=125

Ping statistics for 64.100.0.3:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 2ms, Maximum = 14ms, Average = 11ms
```
