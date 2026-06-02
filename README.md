# Multi-Agent Vulnerability Scanner

A multi-agent system for automated web vulnerability discovery, built during an internship at JD.com (2025.07–2025.09).

## Overview

The system uses a multi-agent architecture orchestrated with the [Dify](https://dify.ai) framework, combining LLM reasoning with a structured knowledge base to detect and analyze web vulnerabilities.

**Key components:**

- **Orchestration**: Dify-based agent pipeline with specialized sub-agents for reconnaissance, exploitation, and reporting
- **Knowledge base**: NVD/CVE database integrated via RAG for vulnerability context and CVE matching
- **Workflow**: Target enumeration → attack surface analysis → vulnerability probing → CVE correlation → report generation

## Architecture

```
Input: target URL / IP
       │
       ▼
┌─────────────────────┐
│  Recon Agent        │  Port scan, service fingerprinting, tech stack detection
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Analysis Agent     │  Surface enumeration, input vector mapping
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Exploit Agent      │  CVE lookup via NVD RAG, PoC matching, probe execution
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Report Agent       │  Structured vulnerability report with CVSS scoring
└─────────────────────┘
```

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Agent orchestration | Dify |
| Knowledge base | NVD/CVE database via RAG |
| LLM backbone | API-based LLM (GPT-4 / compatible) |
| Infra | Docker, REST APIs |

## Scope and Limitations

This repository contains the architecture description and representative code from a JD.com internship project. The full production codebase is proprietary. This is intended as a portfolio reference.

All testing was conducted on authorized internal targets only. This tool is intended for authorized security assessments.

## Author

Lve Meng (蒙略) — [ml130@mail.ustc.edu.cn](mailto:ml130@mail.ustc.edu.cn)
