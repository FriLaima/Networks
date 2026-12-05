# Troubleshoot Connectivity Issues - Physical Mode
## 📄Description


## 📌Objectives
✔  <br> 
✔  <br> 
✔  <br>
✔  <br>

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
| **Device** | **Problem** | **Solution** |
|---|---|---|
| **PC-A** | Default gateway was missing. | Set the default gateway to `192.168.1.1`. |
| ** ** |   |   |
| ** ** |   |   |
| ** ** |   |   |
| ** ** |   |   |
| ** ** |   |   |

## ⚙️Configuration changes
<h3><b>Router RTA-A<br></b></h3>

```

```

<h3><b>Switch SW1<br></b></h3>

```

```

## 🧪Testing

```
R1#ping 209.165.200.226

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 209.165.200.226, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/0 ms
```

```
S1#ping 209.165.200.226

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 209.165.200.226, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/0 ms
```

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
➜  <br>
➜  <br>
➜  <br>
➜  <br>
