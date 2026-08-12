# AI-Powered Security Log Analysis

A hands-on SOC lab exploring how **prompting strategy** affects the quality of AI-assisted security log analysis — comparing a single general-purpose prompt against specialized, role-based prompts across IDS, SIEM, and firewall log sources.

## Scenario

As a SOC analyst evaluating how to integrate Large Language Models (LLMs) into daily workflows, the core question this lab answers is:

> Is it more effective to feed an AI model all security logs at once with one general prompt, or to use specialized, role-based prompts tailored to each log source?

## Objective

Evaluate and compare **general vs. specialized prompting techniques** when using an LLM (ChatGPT) for cybersecurity log analysis, across three log sources:

- **IDS logs** — Palo Alto Threat Prevention
- **SIEM logs** — Splunk Enterprise Security
- **Firewall logs** — Fortinet FortiGate

## Repository Structure

```
AI-Powered-Security-Log-Analysis/
├── README.md
├── docs/
│   ├── exercise-01-general-prompt.md        # Broad, single-prompt analysis
│   ├── exercise-02-specialized-prompts.md   # Role-based, targeted prompts
│   └── ai-in-soc-investigations.md          # Write-up: AI's role in SOC work
└── screenshots/
    ├── exercise-01/   # 10 screenshots, in step order
    └── exercise-02/   # 8 screenshots, in step order
```

## Lab Exercises

| Exercise | Approach | Details |
|---|---|---|
| [Exercise 01](docs/exercise-01-general-prompt.md) | Single comprehensive prompt for mixed IDS/SIEM/firewall logs | Baseline test of generalized AI analysis |
| [Exercise 02](docs/exercise-02-specialized-prompts.md) | Three separate role-based prompts (IDS analyst, SOC analyst, network security engineer) | Tests whether targeted framing improves depth/accuracy |

## Key Finding

Specialized, role-based prompting produced **more focused, context-aware, and actionable** output than a single general prompt covering all log types at once. Framing the AI's role narrowly (e.g., "Act as a network security engineer analyzing firewall logs") consistently sharpened its risk classification and remediation guidance compared to a broad "analyze everything" instruction.

See [`docs/ai-in-soc-investigations.md`](docs/ai-in-soc-investigations.md) for a full discussion of how AI fits into SOC workflows.

## How to Use This Repo

```bash
git clone <your-repo-url>
cd AI-Powered-Security-Log-Analysis
```

Screenshots are numbered sequentially within each exercise folder and correspond directly to the step order documented in the markdown files under `docs/`.

## Tools Used

- ChatGPT (chatgpt.com)
- Windows 11 lab VM
- Sample Logs for AI Analysis (IDS, SIEM, firewall)

## License

This repository documents a personal training lab exercise for educational/portfolio purposes.
