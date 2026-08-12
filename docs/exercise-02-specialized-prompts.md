# Exercise 02: Executing Targeted Log Analysis with Specialized AI Prompts

## Lab Scenario

After evaluating the generalist approach in Exercise 01, this exercise tests a more refined strategy: three different, specialized prompts, each asking the AI to adopt a specific role — an **IDS analyst**, a **SOC analyst**, and a **network security engineer** — one per log source. The goal is to determine whether targeted prompting yields more focused, detailed, and actionable analysis.

## Lab Objective

Craft and execute specialized, role-based prompts for IDS, SIEM, and firewall logs to generate a more detailed, context-aware analysis from ChatGPT.

## Setup

1. Launch **CSA-Windows 11** and log in (`Admin` / `admin@123`).
2. Navigate to `chat.openai.com` and log in (or sign up).
3. Open **Documents → Sample Logs for AI Analysis.pdf** to copy each log block as needed.

---

## Part 1: IDS Logs — "Act as an intrusion detection analyst"

### Prompt

```
Act as a cybersecurity analyst specializing in intrusion detection. Your task is to analyze IDS logs and detect malicious patterns such as brute-force attacks, SQL injections, and unauthorized access attempts. Below are IDS logs containing various security events. Some events may indicate normal behavior, while others may be threats. Analyze the logs to identify security risks, classify their severity, and recommend actions. Ask clarifying questions if needed.
```

The first IDS log was copied from `Sample Logs for AI Analysis.pdf`, prefaced with "Here are the IDS logs:", and submitted.

### Step 1 — IDS Alerts 1 & 2: SQL Injection + RDP Brute Force

The AI classifies the SQL injection attempt with actionable steps (investigate the source host, review logs for vulnerabilities), and separately identifies the RDP brute force as a critical external actor attempting initial access — prioritizing blocking the source IP and checking destination authentication logs.

![IDS Alerts 1 & 2 - SQL Injection & RDP Brute Force](../screenshots/exercise-02/01-ids-alerts-1-2-sql-rdp.png)

### Step 2 — IDS Alert 3: Suspicious Network Activity + Clarifying Questions

The internal-to-internal traffic is correctly interpreted as a potential indicator of lateral movement, with a recommendation to investigate the business purpose and use network monitoring tools to inspect packet data. The response closes with clarifying questions.

![IDS Alert 3 - Suspicious Activity + Clarifying Questions](../screenshots/exercise-02/02-ids-alert-3-clarifying-qs.png)

---

## Part 2: SIEM Logs — "Act as a SOC analyst"

### Prompt

```
Act as a SOC analyst reviewing SIEM logs. Your task is to examine security event logs for anomalies related to failed logins, privilege escalation, and data exfiltration. Below are SIEM logs from multiple sources. Some entries may be normal, while others may indicate security threats. Review the logs, detect anomalies, and suggest possible remediation steps. Ask for additional details if needed.
```

The SIEM log block was copied from the PDF, prefaced with "Here are the SIEM logs:", and submitted in a new chat.

### Step 3 — SIEM prompt + Alert 1: Failed Admin Login

The failed login for the `Admin` account is correctly identified. The recommendation suggests implementing an account lockout policy and a threshold-based alert to distinguish a single typo from a sustained brute-force attempt.

![SIEM prompt + Alert 1 - Failed Login](../screenshots/exercise-02/03-siem-prompt-and-alert-1-failed-login.png)

### Step 4 — SIEM Alerts 2 & 3: Unauthorized File Access + Security Log Cleared

Alert 2 correctly identifies user `JohnDoe` attempting to access a restricted resource, applying least-privilege reasoning and recommending manager verification. Alert 3 flags the cleared security log as highly critical — a common anti-forensic technique — recommending immediate incident response, isolating the Domain Controller, and a deep forensic investigation.

![SIEM Alerts 2 & 3 - File Access & Log Cleared](../screenshots/exercise-02/04-siem-alerts-2-3-fileaccess-logcleared.png)

### Step 5 — SIEM Clarifying Questions

The AI closes the SIEM analysis with clarifying questions to refine its assessment further.

![SIEM Clarifying Questions](../screenshots/exercise-02/05-siem-clarifying-qs.png)

---

## Part 3: Firewall Logs — "Act as a network security engineer"

### Prompt

```
Act as a network security engineer, analyzing firewall logs. Your objective is to identify unauthorized access attempts, potential botnet activity, and unusual outbound connections. Below are firewall logs that include normal and suspicious network activity. Some events may indicate threats like unauthorized remote access or data leakage. Analyze the logs, detect potential threats, classify risk levels, and provide recommendations. Ask for more details if needed.
```

The firewall log block was copied from the PDF and submitted in a new chat.

### Step 6 — Firewall prompt + Alert 1: Suspicious HTTPS Traffic

The allowed HTTPS traffic to a public DNS address is flagged as possible C2 (Command and Control) communication hiding within encrypted traffic. The recommendation suggests investigating the endpoint and conducting malware scans.

![Firewall prompt + Alert 1 - Suspicious HTTPS](../screenshots/exercise-02/06-firewall-prompt-and-alert-1-https.png)

### Step 7 — Firewall Alerts 2 & 3: Unauthorized SMB Access + DNS Tunneling

Alert 2 identifies the blocked internal SMB traffic as a potential sign of lateral movement by malware (e.g., a worm), recommending a malware scan and tighter SMB rules. Alert 3 identifies the blocked DNS activity as a high-risk attempt to bypass security controls (DNS tunneling).

![Firewall Alerts 2 & 3 - SMB & DNS Tunneling](../screenshots/exercise-02/07-firewall-alerts-2-3-smb-dns.png)

### Step 8 — Firewall Remediation + Clarifying Questions

Final remediation guidance recommends investigating the compromised host and enabling advanced DNS security features on the firewall, followed by clarifying questions to refine the analysis.

![Firewall Remediation + Clarifying Questions](../screenshots/exercise-02/08-firewall-remediation-clarifying-qs.png)

---

## Outcome

This lab successfully generated a more focused and detailed log analysis by using specialized, role-based AI prompts — one prompt per log source, each framed with a specific analyst persona (intrusion detection analyst, SOC analyst, network security engineer). Compared to Exercise 01's single general prompt, the specialized approach produced tighter, more context-aware reasoning per log type and more directly actionable remediation guidance.
