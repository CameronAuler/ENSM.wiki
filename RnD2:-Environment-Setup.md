The ENSM testing environment requires a protected private network to train and test the ENSM AI analysis engine. Running scans and exploits on a public-facing network can present serious security risks that must be avoided. The private network will also allow the ENSM team to collect training data as the test network will be configured to gather security logs as an additional source for training data. The testing environment will be running on a dedicated ENSM server which removes risks and resource allocation for running a lab environment on personal systems.

The ENSM testing environment will utilize a basic WAN-to-LAN network structure with the LAN being completely isolated except for a Wireguard VPN tunnel that will allow the developers to access the LAN remotely. We will be using a firewall to segment the network and separate it, blocking all connections to the LAN. In terms of servers, we plan on having DHCP, SMTP, DNS, AD, and logging. These protocols are not set in stone and additional servers may be added for testing purposes. The variety of servers will allow us to train our AI with a multitude of different protocols so that it is optimally prepared for any threats it may face.

## Server Configuration Information
| OS | Service |
| -- | ------- |
| Ubuntu | SIEM |
| Ubuntu | DHCP |
| Kali | Threat |
| Pfsense | Firewall |
| CentOS | Web services |
| Windows Server | DNS/AD |
| Windows Server | SMTP |
| Windows WKS | Workstation |

 ## Testing Environment Network Map
![](https://github.com/CameronAuler/ENSM/blob/43bef9826cf9b2f570eb3d61f3ed65d277186695/Files/Testing%20Environment/Lab%20Environment%20Network%20Map.png)