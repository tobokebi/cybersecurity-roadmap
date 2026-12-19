# Phase 5 — Specialist Foundations

**Level:** Intermediate to advanced | **Duration:** 8 weeks

Explore each area before choosing one or two for deeper study.

## Cloud security
Learn shared responsibility, IAM, least privilege, network segmentation, encryption, audit logs and secure storage.
Resources: [AWS Security](https://docs.aws.amazon.com/security/), [Microsoft Security](https://learn.microsoft.com/security/), [Google Cloud Security](https://cloud.google.com/security), [Prowler](https://github.com/prowler-cloud/prowler).
Exercise: review a supplied training configuration and identify excessive permissions. Do not assess cloud accounts without authorization.

## Digital forensics
Learn evidence integrity, hashing, chain of custody, filesystem artifacts, metadata, timelines and memory-forensics concepts.
Resources: [Volatility 3](https://github.com/volatilityfoundation/volatility3), [Autopsy](https://github.com/sleuthkit/autopsy), [The Sleuth Kit](https://github.com/sleuthkit/sleuthkit), [NIST CFReDS](https://cfreds.nist.gov/).
Exercise: report on a public training dataset, recording source, hash, tool version, method and limitations.

## OSINT
Learn source evaluation, corroboration, public-source research, metadata awareness and privacy-preserving reporting.
Resources: [OSINT Framework](https://osintframework.com/), [Bellingcat Toolkit](https://bellingcat.gitbook.io/toolkit), [ExifTool](https://github.com/exiftool/exiftool).
Exercise: verify a public claim using reputable sources. Do not doxx or target private individuals.

## DevSecOps
Learn secure CI/CD, static analysis, dependency scanning, SBOMs, container security, infrastructure-as-code checks and secrets scanning.
Resources: [OpenSSF](https://openssf.org/), [Trivy](https://github.com/aquasecurity/trivy), [Checkov](https://github.com/bridgecrewio/checkov), [Gitleaks](https://github.com/gitleaks/gitleaks).
Exercise: add dependency and secret checks to a demo repository containing no real secrets.

## Cryptography
Learn threat models, symmetric encryption, public-key cryptography, signatures, key exchange, certificate validation and key management.
Resources: [Crypto 101](https://crypto101.io/), [CryptoHack](https://cryptohack.org/), [NIST CSRC](https://csrc.nist.gov/).
Do not invent cryptographic algorithms for real security. Use reviewed libraries and protocols.
