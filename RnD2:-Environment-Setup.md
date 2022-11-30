The ENSM testing environment requires a protected private network to train and test the ENSM AI analysis engine. Running scans and exploits on a public-facing network can present serious security risks that must be avoided. The private network will also allow the ENSM team to collect training data as the test network will be configured to gather security logs as an additional source for training data. The testing environment will be running on a dedicated ENSM server which removes risks and resource allocation for running a lab environment on personal systems.



We will need to create our virtual machines to use in log gathering

<html>
<body>
<!--StartFragment-->

OS | Service
-- | --
Ubuntu | SIEM
Unbuntu | DHCP
Kali | Threat
Vyos | Firewall
Vyos | Firewall
CentOS | HTTPD/Apache
Windows Server | DNS
Windows Server | SMTP
Windows WKS | Workstation

<!--EndFragment-->
</body>
</html>

