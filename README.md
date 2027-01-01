![Awesome Threat Research & Incident Consulting Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Threat Research & Incident Consulting

## 🔍 Top Threat Research & Incident Consulting Ecosystem



**Curated List of SaaS/Consulting Services & Open-Source GitHub Projects**  

*Focused on Digital Forensics & Incident Response (DFIR), Threat Intelligence Research, Malware Analysis, Compromise Assessments & Adversary Hunting*  

**Last updated: January 2027**



This repository tracks notable **SaaS/Consulting Services** and **open-source projects** for **Threat Research & Incident Consulting**. These platforms, response teams, and toolkits investigate advanced persistent threats (APTs), perform rapid breach triage, collect volatile forensic artifacts, reverse-engineer malware, enrich indicators of compromise (IoCs), and guide organizations through incident containment and recovery.



**Examples** include Palo Alto Networks Unit 42 Threat Research & Consulting, Mandiant, CrowdStrike Services, Sygnia, Kroll, Cisco Talos, Microsoft DART, SentinelOne, Sophos MDR, and Red Canary (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project used by incident responders, threat researchers, and DFIR consultants—covering live endpoint triage, memory forensics, threat intelligence platforms, malware sandboxes, and YARA/Sigma detection rules.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🏢 SaaS & Hosted Platforms](#-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)



## 📊 Sector Overview & Market Dynamics

The global **Incident Response & Threat Intelligence** market is valued at approximately **$35B–$45B+**, driven by escalating ransomware, nation-state intrusions, and strict regulatory breach-disclosure mandates. The sector is **moderately fragmented**, with a top tier of hyperscale security vendors (Microsoft, Palo Alto Networks, CrowdStrike, Google/Mandiant) capturing enterprise retainers alongside specialized boutique DFIR consultancies and a thriving open-source tooling ecosystem.

## 🏢 SaaS & Hosted Platforms

| Platform / Consultancy | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft DART (Detection and Response Team)](https://microsoft.com)** | Microsoft's elite on-site and remote incident response team specializing in hybrid cloud/Entra ID compromises, nation-state investigations, and recovery. | ~$250/hr+ (~$15,000/retainer) | 30-day Microsoft Defender XDR trial (up to 25 endpoints) | ~$245B annual revenue |
| **[Cisco Talos Incident Response & Intelligence](https://talosintelligence.com)** | One of the largest commercial threat intelligence and emergency IR teams researching zero-day vulnerabilities, malware campaigns, and global telemetry. | ~$250/hr+ (~$20,000/yr retainer) | Free Talos Intelligence portal & Snort community ruleset | ~$54B annual revenue |
| **[Palo Alto Networks Unit 42 Threat Research & Consulting](https://paloaltonetworks.com)** | Global threat intelligence team and incident response practice delivering proactive cyber risk assessments, ransomware recovery, and adversary research. | ~$300/hr+ (~$25,000/yr retainer) | Free Unit 42 threat intelligence feed & 14-day Cortex XDR trial | ~$8.0B annual revenue |
| **[Mandiant (Google Cloud)](https://mandiant.com)** | Premier frontline incident response, compromise assessment, and nation-state threat intelligence organization backed by deep visibility into global cyber intrusions. | ~$350/hr+ (~$30,000/yr retainer) | 30-day Google Security Operations guided trial | $5.4B acquisition (Google Cloud) |
| **[CrowdStrike Services](https://crowdstrike.com)** | Incident response, tabletop exercise, and proactive adversary hunting practice powered by the Falcon platform and CrowdStrike Counter Adversary Operations. | ~$18.99/endpoint/mo (~$350/hr+ IR) | 15-day Falcon Prevent free trial (up to 10 endpoints, no CC required) | ~$3.9B ARR |
| **[Kroll Cyber Risk](https://kroll.com)** | Global digital forensics, incident response (DFIR), managed detection, and cyber investigation firm handling complex regulatory and legal breach engagements. | ~$300/hr+ (~$15,000/yr retainer) | Free 30-minute initial breach triage consultation | ~$1.8B annual revenue |
| **[Sophos MDR & Incident Response](https://sophos.com)** | 24/7 threat hunting, breach containment, and root-cause investigation service paired with Sophos X-Ops threat research. | ~$12/endpoint/mo (MDR Essential) | 30-day Sophos MDR & Intercept X free trial (up to 25 users) | ~$1.0B+ annual revenue |
| **[SentinelOne Vigilance Respond & WatchTower](https://sentinelone.com)** | Managed detection, threat hunting, and digital forensics retainer services backed by autonomous endpoint/cloud telemetry and PinnacleOne threat research. | ~$15/endpoint/mo (Singularity + Vigilance) | 14-day Singularity platform guided trial | ~$820M ARR |
| **[Secureworks Incident Response & Counter Threat Unit](https://secureworks.com)** | Global incident management, emergency breach response, and threat intelligence practice supported by Taegis XDR telemetry. | ~$12/endpoint/mo (~$250/hr+ IR) | Free Taegis XDR interactive tour & 14-day PoC trial | ~$330M annual revenue ($859M acq.) |
| **[Recorded Future (Insikt Group)](https://recordedfuture.com)** | Real-time threat intelligence platform and research division providing adversary tracking, dark web monitoring, and vulnerability prioritization for IR teams. | ~$15,000/yr (Intelligence Cloud starter) | Free Recorded Future Express browser extension (limited IoC lookups) | ~$300M+ ARR ($2.65B acq.) |
| **[Sygnia](https://sygnia.co)** | Elite cyber readiness and incident response consultancy specializing in rapid containment, high-stakes breach recovery, and purple-team resilience engineering. | ~$350/hr+ (~$25,000/yr retainer) | Free 1-hour emergency breach readiness consultation | ~$250M+ valuation |
| **[Red Canary](https://redcanary.com)** | Managed detection and response (MDR) and threat research provider renowned for behavioral detection engineering, atomic testing, and rapid incident triage. | ~$10/endpoint/mo (MDR) | Free Atomic Red Team library & 14-day MDR trial | ~$100M+ ARR |



## 🛠️ Open-Source GitHub Projects

- **[Ghidra](https://github.com/NationalSecurityAgency/ghidra)** [![GitHub_Stars](https://img.shields.io/github/stars/NationalSecurityAgency/ghidra?style=social&color=white)](https://github.com/NationalSecurityAgency/ghidra/stargazers)  
  Open-source software reverse engineering (SRE) suite developed by the NSA for disassembling, decompiling, and analyzing malicious binaries during deep threat research.

- **[CyberChef](https://github.com/gchq/CyberChef)** [![GitHub_Stars](https://img.shields.io/github/stars/gchq/CyberChef?style=social&color=white)](https://github.com/gchq/CyberChef/stargazers)  
  The Cyber Swiss Army Knife for decoding obfuscated payloads, base64/XOR malware droppers, and network captures during live investigations.

- **[osquery](https://github.com/osquery/osquery)** [![GitHub_Stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers)  
  SQL-powered operating system instrumentation and analytics framework enabling incident responders to query endpoint state across macOS, Windows, and Linux.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Open-source XDR and SIEM platform providing unified endpoint security, threat detection, incident response, and compliance monitoring.

- **[Atomic Red Team](https://github.com/redcanaryco/atomic-red-team)** [![GitHub_Stars](https://img.shields.io/github/stars/redcanaryco/atomic-red-team?style=social&color=white)](https://github.com/redcanaryco/atomic-red-team/stargazers)  
  Library of small, portable adversary emulation tests mapped to MITRE ATT&CK developed by Red Canary to validate detections and incident response playbooks.

- **[Sigma](https://github.com/SigmaHQ/sigma)** [![GitHub_Stars](https://img.shields.io/github/stars/SigmaHQ/sigma?style=social&color=white)](https://github.com/SigmaHQ/sigma/stargazers)  
  Generic, open-source signature format and rule repository enabling threat researchers to write portable log detections convertible into Splunk, Elastic, Sentinel, and QRadar queries.

- **[YARA / YARA-X](https://github.com/VirusTotal/yara)** [![GitHub_Stars](https://img.shields.io/github/stars/VirusTotal/yara?style=social&color=white)](https://github.com/VirusTotal/yara/stargazers)  
  Essential pattern-matching Swiss Army knife for threat researchers and malware analysts to identify, classify, and hunt malware families across files and memory.

- **[Zeek](https://github.com/zeek/zeek)** [![GitHub_Stars](https://img.shields.io/github/stars/zeek/zeek?style=social&color=white)](https://github.com/zeek/zeek/stargazers)  
  Powerful open-source network security monitor (NSM) generating rich, structured transaction logs for deep packet inspection and threat hunting.

- **[OpenCTI](https://github.com/OpenCTI-Platform/opencti)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenCTI-Platform/opencti?style=social&color=white)](https://github.com/OpenCTI-Platform/opencti/stargazers)  
  Modern open-source Cyber Threat Intelligence (CTI) knowledge management platform structuring technical and strategic intelligence using STIX 2.1 standards.

- **[MISP (Malware Information Sharing Platform)](https://github.com/MISP/MISP)** [![GitHub_Stars](https://img.shields.io/github/stars/MISP/MISP?style=social&color=white)](https://github.com/MISP/MISP/stargazers)  
  Industry-standard open-source threat intelligence and sharing platform for storing, correlating, and distributing structured IoCs, threat actor profiles, and TTPs.

- **[Suricata](https://github.com/OISF/suricata)** [![GitHub_Stars](https://img.shields.io/github/stars/OISF/suricata?style=social&color=white)](https://github.com/OISF/suricata/stargazers)  
  High-performance open-source IDS, IPS, and network security monitoring engine capable of real-time intrusion detection and PCAP processing.

- **[TheHive](https://github.com/TheHive-Project/TheHive)** [![GitHub_Stars](https://img.shields.io/github/stars/TheHive-Project/TheHive?style=social&color=white)](https://github.com/TheHive-Project/TheHive/stargazers)  
  Scalable open-source Security Incident Response Platform (SIRP) designed for SOCs and CSIRTs to collaborate on investigations, observables, and alert triage.

- **[Velociraptor](https://github.com/Velocidex/velociraptor)** [![GitHub_Stars](https://img.shields.io/github/stars/Velocidex/velociraptor?style=social&color=white)](https://github.com/Velocidex/velociraptor/stargazers)  
  Advanced open-source endpoint visibility, digital forensics, and incident response (DFIR) platform utilizing VQL (Velociraptor Query Language) for rapid fleet-wide triage and hunting.

- **[IntelOwl](https://github.com/intelowlproject/IntelOwl)** [![GitHub_Stars](https://img.shields.io/github/stars/intelowlproject/IntelOwl?style=social&color=white)](https://github.com/intelowlproject/IntelOwl/stargazers)  
  Open-source OSINT and threat intelligence orchestration platform aggregating dozens of external analyzers and malware scanners via a single REST API.

- **[Volatility 3](https://github.com/volatilityfoundation/volatility3)** [![GitHub_Stars](https://img.shields.io/github/stars/volatilityfoundation/volatility3?style=social&color=white)](https://github.com/volatilityfoundation/volatility3/stargazers)  
  World's most widely used open-source memory forensics framework for extracting running processes, injected code, network sockets, and rootkits from RAM dumps.

- **[Autopsy & The Sleuth Kit](https://github.com/sleuthkit/autopsy)** [![GitHub_Stars](https://img.shields.io/github/stars/sleuthkit/autopsy?style=social&color=white)](https://github.com/sleuthkit/autopsy/stargazers)  
  Full-disk digital forensics platform for deleted file recovery, timeline analysis, and keyword/hash searching on seized storage media.

- **[Timesketch](https://github.com/google/timesketch)** [![GitHub_Stars](https://img.shields.io/github/stars/google/timesketch?style=social&color=white)](https://github.com/google/timesketch/stargazers)  
  Open-source collaborative forensic timeline analysis tool developed by Google enabling investigators to query, annotate, and visualize millions of host/cloud events.

- **[GRR Rapid Response](https://github.com/google/grr)** [![GitHub_Stars](https://img.shields.io/github/stars/google/grr?style=social&color=white)](https://github.com/google/grr/stargazers)  
  Open-source remote live forensics framework developed by Google for scalable incident response, memory analysis, and artifact collection across thousands of endpoints.

- **[Hayabusa](https://github.com/Yamato-Security/hayabusa)** [![GitHub_Stars](https://img.shields.io/github/stars/Yamato-Security/hayabusa?style=social&color=white)](https://github.com/Yamato-Security/hayabusa/stargazers)  
  Blazingly fast Windows Event Log timeline generator and threat hunting tool written in Rust with built-in Sigma rule detection for rapid IR triage.

- **[Chainsaw](https://github.com/WithSecureLabs/chainsaw)** [![GitHub_Stars](https://img.shields.io/github/stars/WithSecureLabs/chainsaw?style=social&color=white)](https://github.com/WithSecureLabs/chainsaw/stargazers)  
  High-speed forensic triage tool written in Rust for rapidly searching, hunting, and extracting threats from Windows Event Logs, Shimcache, Amcache, and SRUM.

- **[Arkime (formerly Moloch)](https://github.com/arkime/arkime)** [![GitHub_Stars](https://img.shields.io/github/stars/arkime/arkime?style=social&color=white)](https://github.com/arkime/arkime/stargazers)  
  Large-scale full packet capture (PCAP) indexing, session reconstruction, and network threat hunting platform.

- **[Plaso (log2timeline)](https://github.com/log2timeline/plaso)** [![GitHub_Stars](https://img.shields.io/github/stars/log2timeline/plaso?style=social&color=white)](https://github.com/log2timeline/plaso/stargazers)  
  Automated forensic artifact extraction engine that parses file systems, Windows Event Logs, registry hives, and browser histories into super-timelines for Timesketch.

- **[CAPEv2 (Malware Configuration And Payload Extraction)](https://github.com/kevoreilly/CAPEv2)** [![GitHub_Stars](https://img.shields.io/github/stars/kevoreilly/CAPEv2?style=social&color=white)](https://github.com/kevoreilly/CAPEv2/stargazers)  
  Leading open-source automated malware sandbox derived from Cuckoo, engineered to detonate samples, unpack payloads, and extract C2 configurations.

- **[Thor Lite / Loki (Simple IOC Scanner)](https://github.com/Neo23x0/Loki)** [![GitHub_Stars](https://img.shields.io/github/stars/Neo23x0/Loki?style=social&color=white)](https://github.com/Neo23x0/Loki/stargazers)  
  Lightweight open-source Indicator of Compromise (IoC) and YARA scanner designed for rapid incident triage across compromised endpoints.

- **[Cortex](https://github.com/TheHive-Project/Cortex)** [![GitHub_Stars](https://img.shields.io/github/stars/TheHive-Project/Cortex?style=social&color=white)](https://github.com/TheHive-Project/Cortex/stargazers)  
  Open-source observable analysis and active response engine supporting 150+ analyzers (VirusTotal, AbuseIPDB, Shodan, YARA) to enrich IoCs at scale.

- **[DFIR-IRIS](https://github.com/dfir-iris/iris-web)** [![GitHub_Stars](https://img.shields.io/github/stars/dfir-iris/iris-web?style=social&color=white)](https://github.com/dfir-iris/iris-web/stargazers)  
  Collaborative open-source incident response management platform built by DFIR analysts to track timelines, IoCs, assets, evidence, and automated enrichment modules.

- **[Eric Zimmerman's DFIR Tools](https://github.com/EricZimmerman/Get-ZimmermanTools)** [![GitHub_Stars](https://img.shields.io/github/stars/EricZimmerman/Get-ZimmermanTools?style=social&color=white)](https://github.com/EricZimmerman/Get-ZimmermanTools/stargazers)  
  Comprehensive suite of open-source Windows forensic parsers (`EvtxECmd`, `MFTECmd`, `RegistryExplorer`, `AmcacheParser`, `PECmd`) indispensable for breach investigations.


## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Threat-Research-Incident-Consulting&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Threat-Research-Incident-Consulting&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Threat Research & Incident Consulting**! If you find this curated list of DFIR platforms, threat intelligence tools, and incident response resources helpful, please **star ⭐, fork 🍴, and share 📢** this repository with your security team and community.

[![Sponsor](https://img.shields.io/badge/Sponsor-Buy%20Me%20a%20Coffee-ea4aaa?style=for-the-badge&logo=github-sponsors&logoColor=white)](https://github.com/sponsors/ishandutta2007)

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Threat-Research-Incident-Consulting&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Threat-Research-Incident-Consulting_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Threat-Research-Incident-Consulting_growth.svg">
  </picture>
</a>
