# Awesome-Threat-Research-Incident-Consulting

# Top Threat Research & Incident Consulting Ecosystem

**Curated List of SaaS/Consulting Services & Open-Source GitHub Projects**  
*Focused on Digital Forensics & Incident Response (DFIR), Threat Intelligence Research, Malware Analysis, Compromise Assessments & Adversary Hunting*  
**Last updated: January 2027**

This repository tracks notable **SaaS/Consulting Services** and **open-source projects** for **Threat Research & Incident Consulting**. These platforms, response teams, and toolkits investigate advanced persistent threats (APTs), perform rapid breach triage, collect volatile forensic artifacts, reverse-engineer malware, enrich indicators of compromise (IoCs), and guide organizations through incident containment and recovery.

**Examples** include Palo Alto Networks Unit 42 Threat Research & Consulting, Mandiant, CrowdStrike Services, Sygnia, Kroll, Cisco Talos, Microsoft DART, SentinelOne, Sophos MDR, and Red Canary (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project used by incident responders, threat researchers, and DFIR consultants—covering live endpoint triage, memory forensics, threat intelligence platforms, malware sandboxes, and YARA/Sigma detection rules.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palo Alto Networks Unit 42 Threat Research & Consulting](https://paloaltonetworks.com)**  
  Global threat intelligence team and incident response practice delivering proactive cyber risk assessments, ransomware negotiation/recovery, and adversary research.

- **[Mandiant (Google Cloud)](https://mandiant.com)**  
  Premier frontline incident response, compromise assessment, and nation-state threat intelligence organization backed by deep visibility into global cyber intrusions.

- **[CrowdStrike Services](https://crowdstrike.com)**  
  Incident response, tabletop exercise, and proactive adversary hunting practice powered by the Falcon platform and CrowdStrike Counter Adversary Operations.

- **[Sygnia](https://sygnia.co)**  
  Elite cyber readiness and incident response consultancy specializing in rapid containment, high-stakes breach recovery, and purple-team resilience engineering.

- **[Kroll Cyber Risk](https://kroll.com)**  
  Global digital forensics, incident response (DFIR), managed detection, and cyber investigation firm handling complex regulatory and legal breach engagements.

- **[Cisco Talos Incident Response & Intelligence](https://talosintelligence.com)**  
  One of the largest commercial threat intelligence and emergency IR teams researching zero-day vulnerabilities, malware campaigns, and global telemetry.

- **[Microsoft DART (Detection and Response Team)](https://microsoft.com)**  
  Microsoft's elite on-site and remote incident response team specializing in hybrid cloud/Entra ID compromises, nation-state investigations, and recovery.

- **[SentinelOne Vigilance Respond & WatchTower](https://sentinelone.com)**  
  Managed detection, threat hunting, and digital forensics retainer services backed by autonomous endpoint/cloud telemetry and PinnacleOne threat research.

- **[Sophos MDR & Incident Response](https://sophos.com)**  
  24/7 threat hunting, breach containment, and root-cause investigation service paired with Sophos X-Ops threat research.

- **[Red Canary](https://redcanary.com)**  
  Managed detection and response (MDR) and threat research provider renowned for behavioral detection engineering, atomic testing, and rapid incident triage.

- **[Recorded Future (Insikt Group)](https://recordedfuture.com)**  
  Real-time threat intelligence platform and research division providing adversary tracking, dark web monitoring, and vulnerability prioritization for IR teams.

- **[Secureworks Incident Response & Counter Threat Unit](https://secureworks.com)**  
  Global incident management, emergency breach response, and threat intelligence practice supported by Taegis XDR telemetry.

## Open-Source GitHub Projects

- **[Velociraptor](https://github.com)**  
  Advanced open-source endpoint visibility, digital forensics, and incident response (DFIR) platform utilizing VQL (Velociraptor Query Language) for rapid fleet-wide triage and hunting.

- **[GRR Rapid Response](https://github.com)**  
  Open-source remote live forensics framework developed by Google for scalable incident response, memory analysis, and artifact collection across thousands of endpoints.

- **[DFIR-IRIS](https://github.com)**  
  Collaborative open-source incident response management platform built by DFIR analysts to track timelines, IoCs, assets, evidence, and automated enrichment modules.

- **[TheHive](https://github.com)**  
  Scalable open-source Security Incident Response Platform (SIRP) designed for SOCs and CSIRTs to collaborate on investigations, observables, and alert triage.

- **[MISP (Malware Information Sharing Platform)](https://github.com)**  
  Industry-standard open-source threat intelligence and sharing platform for storing, correlating, and distributing structured IoCs, threat actor profiles, and TTPs.

- **[OpenCTI](https://github.com)**  
  Modern open-source Cyber Threat Intelligence (CTI) knowledge management platform structuring technical and strategic intelligence using STIX 2.1 standards.

- **[Volatility 3](https://github.com)**  
  World's most widely used open-source memory forensics framework for extracting running processes, injected code, network sockets, and rootkits from RAM dumps.

- **[Timesketch](https://github.com)**  
  Open-source collaborative forensic timeline analysis tool developed by Google enabling investigators to query, annotate, and visualize millions of host/cloud events.

- **[Plaso (log2timeline)](https://github.com)**  
  Automated forensic artifact extraction engine that parses file systems, Windows Event Logs, registry hives, and browser histories into super-timelines for Timesketch.

- **[YARA / YARA-X](https://github.com)**  
  Essential pattern-matching Swiss Army knife for threat researchers and malware analysts to identify, classify, and hunt malware families across files and memory.

- **[Sigma](https://github.com)**  
  Generic, open-source signature format and rule repository enabling threat researchers to write portable log detections convertible into Splunk, Elastic, Sentinel, and QRadar queries.

- **[CAPEv2 (Malware Configuration And Payload Extraction)](https://github.com)**  
  Leading open-source automated malware sandbox derived from Cuckoo, engineered to detonate samples, unpack payloads, and extract C2 configurations.

- **[osquery](https://github.com)**  
  SQL-powered operating system instrumentation and analytics framework enabling incident responders to query endpoint state across macOS, Windows, and Linux.

- **[Hayabusa](https://github.com)**  
  Blazingly fast Windows Event Log timeline generator and threat hunting tool written in Rust with built-in Sigma rule detection for rapid IR triage.

- **[Chainsaw](https://github.com)**  
  High-speed forensic triage tool written in Rust for rapidly searching, hunting, and extracting threats from Windows Event Logs, Shimcache, Amcache, and SRUM.

- **[Eric Zimmerman's DFIR Tools](https://github.com)**  
  Comprehensive suite of open-source Windows forensic parsers (`EvtxECmd`, `MFTECmd`, `RegistryExplorer`, `AmcacheParser`, `PECmd`) indispensable for breach investigations.

- **[Atomic Red Team](https://github.com)**  
  Library of small, portable adversary emulation tests mapped to MITRE ATT&CK developed by Red Canary to validate detections and incident response playbooks.

- **[Cortex](https://github.com)**  
  Open-source observable analysis and active response engine supporting 150+ analyzers (VirusTotal, AbuseIPDB, Shodan, YARA) to enrich IoCs at scale.

- **[IntelOwl](https://github.com)**  
  Open-source OSINT and threat intelligence orchestration platform aggregating dozens of external analyzers and malware scanners via a single REST API.

- **[Ghidra](https://github.com)**  
  Open-source software reverse engineering (SRE) suite developed by the NSA for disassembling, decompiling, and analyzing malicious binaries during deep threat research.

- **[Thor Lite / Loki (Simple IOC Scanner)](https://github.com)**  
  Lightweight open-source Indicator of Compromise (IoC) and YARA scanner designed for rapid incident triage across compromised endpoints.

### Additional Strong Open-Source Options

- **[CyberChef](https://github.com)** for decoding obfuscated payloads, base64/XOR malware droppers, and network captures during live investigations.
- **[Autopsy & The Sleuth Kit](https://github.com)** for full-disk digital forensics, deleted file recovery, and keyword/hash searching on seized storage media.
- **[Arkime (formerly Moloch)](https://github.com)** for large-scale full packet capture (PCAP) indexing, session reconstruction, and network threat hunting.
