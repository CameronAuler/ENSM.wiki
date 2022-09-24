ENVIRONMENT SET UP:

| OS | Service | 
| ---- | ---- | 
| kali | SIEM | 
| Kali | Threat | 
| Vyos | Firewall |
| Vyos | Firewall | 
| CentOS | HTTPD/Apache | 
| Windows Server | DNS | 
| Windows Server | SMTP | 
| Unbuntu | DHCP | 
| Windows WKS | Workstation | 

For design project 1, we will be implementing our base layer infrastructure and network for the rest of our capstone project. The table above shows the machines we will need to configure in order to begin our development. We chose to base our SIEM on a Kali linux box, as the security tools in place for testing will be an invaluable resource to us. The threat is also Kali, as it should be. Our Firewalls will be Vyos, and we plan on using a Wan, DMZ, and Private area plan. In order to generate various logs from common services and operating systems, we will be using various services and boxes including a CentOS HTTPD/Apache server on port 80 (probably also 443), a windows server 2019 DNS server, a windows server 2019 SMTP server, an Ubuntu DHCP server, and a windows workstation for general traffic. These machines and their services are crucial, as they give us platforms to work on and generate logs for later use with our SIEM as well as service and environment testing. 