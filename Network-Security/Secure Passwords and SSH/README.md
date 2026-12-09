# Configure Secure Passwords and SSH
## 📄Description
In this lab, basic security settings were configured on router RTA and switch SW1. Password encryption, local user authentication, and SSH were used to protect network devices from unauthorized access. Unused switch ports were disabled, and login protection was configured to prevent repeated failed login attempts. SSH connections were tested to verify secure remote management.
## 📌Objectives
✔ Configure basic security settings on a router and a switch <br>
✔ Encrypt passwords and set password requirements <br> 
✔ Configure SSH for secure remote access <br>
✔ Disable unused switch ports <br>
✔ Configure login protection and session timeout <br>
✔ Verify SSH connectivity to network devices <br>
## 🌐Network Topology
<img src="images/Topology.png" width="250">

## 📋Addressing Table
| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| RTA | G0/0 | `172.16.1.1` | `255.255.255.0` | N/A |
| PCA | NIC | `172.16.1.10` | `255.255.255.0` | `172.16.1.1` |
| SW1 | VLAN 1 | `172.16.1.2` | `255.255.255.0` | `172.16.1.1` |

## 🖥️PC Configuration
<img src="images/IP Conf PCA.png" width="800">

## ⚙️Router and switch configuration
<h3><b>Router RTA<br></b></h3>

The router was configured with basic security settings. Password encryption was enabled, and a minimum password length was set to 10 characters. A strong enable secret was configured, and DNS lookup was disabled. A domain name and local user account were created for authentication. RSA keys were generated to enable SSH access. Login protection was configured to block login attempts after repeated failures, and the session timeout was set to 6 minutes. <br>

```
Router>enable
Router#conf term
Router(config)#hostname RTA

RTA(config)#interface gigabitethernet 0/0
RTA(config-if)#ip add 172.16.1.1 255.255.255.0
RTA(config-if)#no shutdown
RTA(config-if)#exit

RTA(config)#service password-encryption
RTA(config)#security passwords min-length 10
RTA(config)#enable secret <enable_password>
RTA(config)#no ip domain-lookup
RTA(config)#ip domain-name CCNA.com
RTA(config)#username <username> secret <user_password>
RTA(config)#crypto key generate rsa
```

<h3><b>Switch SW1<br></b></h3>

The switch was configured with a management IP address, default gateway, and basic security settings. Password encryption and local user authentication were enabled. RSA keys were generated, and SSH was configured for secure remote access. Unused switch ports were disabled, and the session timeout was set to 6 minutes. <br>

```
Switch(config)#hostname SW1

SW1(config)#interface vlan 1
SW1(config-if)#ip add 172.16.1.2 255.255.255.0
SW1(config-if)#no shut

SW1(config-if)#exit
SW1(config)#ip default-gateway 172.16.1.1

SW1(config)#interface range fastethernet 0/2 - 24, gigabitethernet 0/2
SW1(config-if-range)#shutdown

SW1(config-if-range)#service password-encryption
SW1(config-if-range)#exit

SW1(config)#enable secret <enable_password>
SW1(config)#no ip domain-lookup
SW1(config)#ip domain-name CCNA.com
SW1(config)#username <username> secret <user_password>
SW1(config)#crypto key generate rsa general-keys modulus 1024
SW1(config)#line vty 0 15
SW1(config-line)#transport input ssh
SW1(config-line)#login local
SW1(config-line)#exec-timeout 6
SW1(config-line)#end

SW1#copy run start
```

## 🧪Testing
SSH connections were tested from PC-A to RTA and SW1 using the configured local username and password. <br>

<img src="images/Check SSH.png" width="700">

Successful SSH connections confirmed that secure remote access was configured correctly.

## 🛠️Troubleshooting 
During configuration, the following settings were checked: <br>
🔴 Correct IP addresses and default gateway <br>
🔴 Router and switch interfaces were enabled <br>
🔴 RSA keys were generated <br>
🔴 SSH was allowed on VTY lines <br>
🔴 Local user authentication was configured <br>
🔴 Unused switch ports were disabled <br>

## 📚What I Learned
<b>During this lab I practiced:</b><br>
➜ How to secure Cisco network devices <br>
➜ How password encryption works in Cisco IOS <br>
➜ How to configure local user authentication <br>
➜ How to generate RSA keys for SSH <br>
➜ How SSH provides secure remote access <br>
➜ How to disable unused switch ports <br>
➜ How to configure login protection and session timeouts <br>
