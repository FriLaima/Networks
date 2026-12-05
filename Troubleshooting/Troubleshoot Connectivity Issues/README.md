# Troubleshoot Connectivity Issues - Physical Mode
## 📄Description
In this lab, several network connectivity issues were identified and resolved in a network consisting of PCs, switches, and routers. The troubleshooting process included checking IP configuration, default gateways, interface speed and duplex settings, and routing information. After identifying the problems, the incorrect settings were corrected and connectivity to an external server was tested.

## 📌Objectives
✔ Identify the Problem. <br> 
✔ Implement Network Changes. <br> 
✔ Verify Full Functionality. <br>
✔ Document Findings and Configuration Changes. <br>

## 🌐Network Topology
<img src="images/Topology.png" width="500">

## 📋Addressing Table
| **Device** | **Interface** | **Address** | **Mask** | **Gateway** |
|---|---|---|---|---|
| **R1** | G0/0/1 | `192.168.1.1` | `255.255.255.0` | N/A |
| **R1** | G0/0/0 | `10.1.1.1` | `255.255.255.252` | N/A |
| **ISP** | G0/0/0 | `10.1.1.2` | `255.255.255.252` | N/A |
| **ISP** | Lo0 | `209.165.200.226` | `255.255.255.255` | N/A |
| **S1** | VLAN 1 | `192.168.1.2` | `255.255.255.0` | `192.168.1.1` |
| **PC-A** | NIC | `192.168.1.10` | `255.255.255.0` | `192.168.1.1` |

## 🔍 Troubleshooting Process
### 1. PC-A

**Problem:**

Default gateway was missing:

```
C:\>ipconfig

FastEthernet0 Connection:(default port)

   Connection-specific DNS Suffix..:
   Link-local IPv6 Address.........: FE80::209:7CFF:FEC6:DE60
   IPv6 Address....................: ::
   IPv4 Address....................: 192.168.1.10
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: ::
                                    0.0.0.0
```

**Solution:**

Set the default gateway to `192.168.1.1`:

```text
C:\>ipconfig

FastEthernet0 Connection:(default port)

   Connection-specific DNS Suffix..:
   Link-local IPv6 Address.........: FE80::209:7CFF:FEC6:DE60
   IPv6 Address....................: ::
   IPv4 Address....................: 192.168.1.10
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: ::
                                    192.168.1.1
```

### 2. S1 F0/5

**Problem:**

Port was configured for 10 Mbps half duplex:

```text
S1#show interfaces fastethernet 0/5
FastEthernet0/5 is up, line protocol is up (connected)
  Hardware is Lance, address is 0001.97a7.3605 (bia 0001.97a7.3605)
  BW 10000 Kbit, DLY 100 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  Keepalive set (10 sec)
  Half-duplex, 10Mb/s
  input flow-control is off, output flow-control is off
  ARP type: ARPA, ARP Timeout 00:04:00
  Last input 00:00:08, output 00:00:05, output hang never
  Last clearing of "show interface" counters never
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 0
  Queueing strategy: fifo
  Output queue :0/40 (size/max)
  5 minute input rate 0 bits/sec, 0 packets/sec
  5 minute output rate 0 bits/sec, 0 packets/sec
     956 packets input, 193351 bytes, 0 no buffer
     Received 956 broadcasts, 0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored, 0 abort
     0 watchdog, 0 multicast, 0 pause input
     0 input packets with dribble condition detected
     2357 packets output, 263570 bytes, 0 underruns
```

**Solution:**

Changed speed to 100 Mbps and duplex to full:

```
S1#show interfaces fastethernet 0/5
FastEthernet0/5 is up, line protocol is up (connected)
  Hardware is Lance, address is 0001.97a7.3605 (bia 0001.97a7.3605)
  BW 10000 Kbit, DLY 100 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  Keepalive set (10 sec)
  Full-duplex, 100Mb/s
  input flow-control is off, output flow-control is off
  ARP type: ARPA, ARP Timeout 00:04:00
  Last input 00:00:08, output 00:00:05, output hang never
  Last clearing of "show interface" counters never
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 0
  Queueing strategy: fifo
  Output queue :0/40 (size/max)
  5 minute input rate 0 bits/sec, 0 packets/sec
  5 minute output rate 0 bits/sec, 0 packets/sec
     956 packets input, 193351 bytes, 0 no buffer
     Received 956 broadcasts, 0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored, 0 abort
     0 watchdog, 0 multicast, 0 pause input
     0 input packets with dribble condition detected
     2357 packets output, 263570 bytes, 0 underruns
```

### 3. S1

**Problem:**

Incorrect default gateway (`192.168.1.0`).

**Solution:**

Changed it to `192.168.1.1`.

### 4. R1 G0/0/1

**Problem:**

Incorrect bandwidth, speed, and duplex settings:

```
interface GigabitEthernet0/0/1
 bandwidth 10000
 ip address 192.168.1.1 255.255.255.0
 duplex half
 speed 10
```

**Solution:**

Removed the bandwidth setting and configured 100 Mbps full duplex:

```
R1(config)#interface gigabitethernet 0/0/1
R1(config-if)#speed 100
R1(config-if)#duplex full
```

### 5. R1

**Problem:**

No default route to the ISP:

```
R1#show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       10.1.1.0/30 is directly connected, GigabitEthernet0/0/0
L       10.1.1.1/32 is directly connected, GigabitEthernet0/0/0
     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.1.0/24 is directly connected, GigabitEthernet0/0/1
L       192.168.1.1/32 is directly connected, GigabitEthernet0/0/1
```

**Solution:**

Added a static default route via `10.1.1.2`:

```
R1(config)#ip route 0.0.0.0 0.0.0.0 10.1.1.2
```

### 6. S1 VLAN 1

**Problem:**

Management interface was administratively down:

```
interface Vlan1
 ip address 192.168.1.2 255.255.255.0
 shutdown
```

**Solution:**

Enabled the interface using no shutdown.

## ⚙️Configuration changes
The connectivity issues were fixed by correcting the device configurations. On PC-A, the missing default gateway was set to `192.168.1.1`. On switch S1, port FastEthernet 0/5 was changed from 10 Mbps half-duplex to 100 Mbps full-duplex, and the incorrect default gateway was changed from `192.168.1.0` to `192.168.1.1`. On router R1, the incorrect bandwidth setting was removed, and the speed and duplex on GigabitEthernet 0/0/1 were set to 100 Mbps and full-duplex. A static default route was also added using `10.1.1.2` as the next hop. Finally, the S1 VLAN 1 management interface was enabled using no shutdown.

## 🧪Testing
<h3><b>Ping from R1 to 209.165.200.226<br></b></h3>

```
R1#ping 209.165.200.226

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 209.165.200.226, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/0 ms
```

<h3><b>Ping from S1 to 209.165.200.226<br></b></h3>

```
S1#ping 209.165.200.226

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 209.165.200.226, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/0 ms
```

<h3><b>Ping from PC-A to 209.165.200.226<br></b></h3>

```
C:\>ping 209.165.200.226

Pinging 209.165.200.226 with 32 bytes of data:

Reply from 209.165.200.226: bytes=32 time=1ms TTL=254
Reply from 209.165.200.226: bytes=32 time=1ms TTL=254
Reply from 209.165.200.226: bytes=32 time<1ms TTL=254
Reply from 209.165.200.226: bytes=32 time<1ms TTL=254

Ping statistics for 209.165.200.226:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 1ms, Average = 0m
```

<h3><b>Ping from PC-A to 192.168.1.1 (default gateway)<br></b></h3>

```
C:\>ping 192.168.1.1

Pinging 192.168.1.1 with 32 bytes of data:

Reply from 192.168.1.1: bytes=32 time=8ms TTL=255
Reply from 192.168.1.1: bytes=32 time<1ms TTL=255
Reply from 192.168.1.1: bytes=32 time<1ms TTL=255
Reply from 192.168.1.1: bytes=32 time=3ms TTL=255

Ping statistics for 192.168.1.1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 8ms, Average = 2ms
```

## 📚What I Learned
<b>During this lab I practiced:</b><br>
➜ How to troubleshoot connectivity issues using network commands and device outputs. <br>
➜ How to identify incorrect IP settings, default gateways, and interface configurations. <br>
➜ How to configure interface speed and duplex settings. <br>
➜ How to add a static default route to provide access to external networks. <br>
➜ How to verify network connectivity after troubleshooting. <br>