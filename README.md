# multi-agent-vuln-scanner

A Dify-based multi-agent system for automated web vulnerability discovery. Built at JD.com (2025.07–2025.09).

Four specialized agents run sequentially. Recon handles port scanning and service fingerprinting. Analysis maps the attack surface. Exploit matches CVEs from the NVD knowledge base and executes probes. Report generates structured findings with CVSS scoring.

## Pipeline

```
Target URL / IP
      │
      ▼
Recon Agent       — port scan, service fingerprinting, tech stack detection
      │
      ▼
Analysis Agent    — surface enumeration, input vector mapping
      │
      ▼
Exploit Agent     — CVE lookup via NVD RAG, PoC matching, probe execution
      │
      ▼
Report Agent      — structured vulnerability report with CVSS scoring
```

## Stack

| Component | Technology |
|-----------|-----------|
| Orchestration | Dify |
| Knowledge base | NVD/CVE via RAG |
| LLM | GPT-4 / compatible |
| Infra | Docker, REST APIs |

## Notes

This repository contains architecture documentation and representative code. The full production codebase is proprietary (JD.com internal). All testing was conducted on authorized internal targets.

## Author

Lve Meng — [ml130@mail.ustc.edu.cn](mailto:ml130@mail.ustc.edu.cn)
