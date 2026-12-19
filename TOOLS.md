# Cybersecurity Tools Directory

A study index, not permission to scan or test systems without authorization.

| Tool | Area | What to learn |
|---|---|---|
| [Wireshark](https://www.wireshark.org/) | Networking | Interpret packet captures |
| [tcpdump](https://www.tcpdump.org/) | Networking | Command-line packet capture concepts |
| [Nmap](https://nmap.org/) | Network inventory | Host/service discovery in an owned lab |
| [OpenSSH](https://www.openssh.com/) | Administration | Secure remote administration |
| [Wazuh](https://wazuh.com/) | Defense | Endpoint monitoring and alerting |
| [Sysmon](https://learn.microsoft.com/sysinternals/downloads/sysmon) | Windows telemetry | Process and system event collection |
| [Sigma](https://github.com/SigmaHQ/sigma) | Detection | Portable detection rules |
| [CyberChef](https://github.com/gchq/CyberChef) | Data analysis | Decode, transform and inspect data |
| [Volatility 3](https://github.com/volatilityfoundation/volatility3) | Forensics | Memory-analysis concepts |
| [Autopsy](https://www.autopsy.com/) | Forensics | Forensic workflows |
| [ExifTool](https://exiftool.org/) | Metadata | Inspect files you own or may examine |
| [Trivy](https://github.com/aquasecurity/trivy) | DevSecOps | Scan your own code and configuration |
| [Gitleaks](https://github.com/gitleaks/gitleaks) | DevSecOps | Detect accidentally committed secrets |
| [OWASP ZAP](https://www.zaproxy.org/) | Web security | Assess your own apps and training labs |
| [Burp Suite Community](https://portswigger.net/burp/communitydownload) | Web security | Inspect web requests in authorized labs |
| [Prowler](https://github.com/prowler-cloud/prowler) | Cloud | Review cloud posture with authorization |

## Lightweight setup
- Start with tools already available in your Linux distribution.
- Prefer sample packet captures and public datasets over multiple VMs.
- Use one isolated training VM at a time if needed.
- Avoid a full SIEM stack until you understand logs.
- Keep backups before changing lab configurations.

## Safe operating habits
1. Verify download sources and releases.
2. Read installation instructions.
3. Inspect scripts before executing them.
4. Do not pipe unknown remote scripts into a root shell.
5. Keep vulnerable labs isolated.
6. Never store real credentials or tokens here.
