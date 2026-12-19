# 12-Month Cybersecurity Roadmap

Adjust the pace to your experience and available hardware. Competence matters more than finishing on a date.

## Stage 1 — Foundations (Months 1–2)

### Month 1: computers and operating systems
- CPU, memory, storage, processes and filesystems.
- Users, groups, permissions, services and processes.
- Linux command line, pipes, text processing and package management.
- Windows basics, PowerShell, Event Viewer and Defender concepts.
- Git, commits, branches and Markdown notes.

**Milestone:** explain how a program runs, identify a process, inspect permissions and manage Linux from the terminal.

### Month 2: networking
- IPv4, subnet masks, gateways and private/public addressing.
- Ethernet, ARP, switching and routing.
- TCP, UDP, ports and sockets.
- DNS, DHCP, HTTP(S), SSH and email protocols.
- TLS certificates and trust.
- Read packet captures and draw a home-network diagram.

**Milestone:** explain a browser request from DNS lookup through connection and HTTP response.

## Stage 2 — Programming and security principles (Months 3–4)

### Month 3: scripting and development
- Python data structures, functions, exceptions, files and tests.
- JSON, CSV, regular expressions and HTTP requests.
- Bash scripting, JavaScript and SQL fundamentals.
- Git workflows and dependency management.

**Practice:** build a log summarizer, file inventory tool and configuration checker using sample data.

### Month 4: security fundamentals
- Confidentiality, integrity and availability.
- Threats, vulnerabilities, likelihood, impact and risk.
- Authentication, authorization and least privilege.
- Hashing vs encryption; symmetric vs asymmetric cryptography.
- MFA, password storage, certificates and TLS.
- Backups, patching, asset inventory and threat modeling.

**Milestone:** threat-model a small application and explain suitable mitigations.

## Stage 3 — Web and application security (Months 5–6)

### Month 5: web foundations
- HTTP methods, status codes, headers and content types.
- Cookies, sessions, browser storage and same-origin concepts.
- HTML, JavaScript, APIs, JSON and SQL.
- Authentication flows and server-side authorization.
- Input validation, output encoding and error handling.

### Month 6: secure application development
- OWASP Top 10 and OWASP ASVS.
- Access-control design and server-side authorization.
- Injection prevention and parameterized queries.
- XSS prevention and output encoding.
- CSRF defenses, secure cookies and session lifecycle.
- File uploads, secrets management and dependency hygiene.
- Logging without exposing credentials or personal data.

Practice in PortSwigger Web Security Academy and OWASP Juice Shop's intended training environment. Document root causes and fixes.

**Milestone:** review a small application, document risks and implement fixes.

## Stage 4 — Defensive security and SOC (Months 7–8)

### Month 7: visibility and detection
- Windows and Linux logs, web logs and network telemetry.
- Event normalization, timestamps and retention.
- SIEM concepts, alert triage and false positives.
- Detection engineering, indicators and threat intelligence.

### Month 8: incident response
- Preparation, identification, containment, eradication and recovery.
- Evidence handling and chain-of-custody basics.
- Incident timelines and severity assessment.
- Safe sample phishing analysis.
- Backup validation and post-incident lessons.

**Milestone:** produce a timeline, triage summary, detection rule and remediation plan for a simulated incident.

## Stage 5 — Specialist foundations (Months 9–10)

Explore each area before choosing a deeper specialization.

### Cloud security
Shared responsibility, IAM, roles, least privilege, network segmentation, encryption, audit logs and secure storage.

### Digital forensics
Evidence integrity, hashes, filesystems, metadata, timelines, memory-forensics concepts and endpoint artifacts.

### OSINT
Source evaluation, corroboration, public-source research, metadata awareness and privacy-preserving reporting. Do not doxx or target private individuals.

### DevSecOps
Secure CI/CD, static analysis, dependency scanning, SBOMs, container security, infrastructure-as-code checks and secrets scanning.

**Milestone:** complete documented exercises in two areas using authorized or public training material.

## Stage 6 — Security engineering and portfolio (Months 11–12+)
- Security architecture and defense in depth.
- Zero Trust and identity/access management.
- Secure software supply chains.
- Governance, risk and compliance.
- Business continuity and disaster recovery.
- Security metrics and communicating risk.
- Research methodology and responsible disclosure.

### Capstone options
1. Secure a sample web application and document design decisions.
2. Build a lightweight log-monitoring tool.
3. Review a deliberately misconfigured cloud training environment.
4. Create a forensic case report from a public training dataset.
5. Design a small organization's security architecture and incident plan.

## Completion criteria
For each topic, explain the concept, complete a safe exercise, describe failure modes, recommend mitigations and document evidence and limitations. Do not measure progress by tools installed or vulnerabilities found.
