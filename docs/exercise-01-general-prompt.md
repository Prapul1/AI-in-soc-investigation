# Exercise 01: Interpreting AI-Driven Analysis from a General Security Prompt

## Lab Scenario

The first task establishes a baseline for AI-assisted log analysis: provide ChatGPT with a broad role and a combined set of logs from multiple security platforms (IDS, SIEM, firewall) at once, then evaluate how well the model parses, differentiates, and analyzes the mixed data using a single, generalized instruction.

## Lab Objective

Use a single, comprehensive prompt to analyze a mixed set of security logs with ChatGPT and evaluate the quality of its generalized analysis.

## Setup

1. Launch the **CSA-Windows 11** lab machine and log in (`Admin` / `admin@123`).
2. Open Google Chrome and navigate to `chatgpt.com`.
3. Sign up or log in to ChatGPT with an existing account.
4. Review the product warnings/disclaimers before proceeding.

## The General Prompt

```
Act as a cybersecurity analyst specializing in intrusion detection and log analysis. I will provide IDS, SIEM, and firewall logs; for each event, output a concise alert block in the following format: header with log type/vendor, then bullets for Timestamp, Source, Destination, Type, Severity, Rule, followed by short sections for Analysis, Risks, False Positive Potential, and Remediation (all clear, actionable, 1-3 sentences or short bullets). Number blocks sequentially, keep language concise, no extra summaries or timelines unless asked, and after listing all events, end with up to three clarifying questions.
```

The **Sample Logs for AI Analysis** file was attached to the ChatGPT message box before running the prompt.

---

## Step-by-Step Results

### Step 1 — Prompt submitted with attached log file

ChatGPT generates a numbered analysis matching the requested format: log details, risks, false positive potential, and remediation for each event.

![General prompt first response](../screenshots/exercise-01/01-general-prompt-first-response.png)

---

### Step 2 — IDS Alert 1: SQL Injection Attempt (Palo Alto Threat Prevention)

An internal host attacking another internal host, high severity, blocked by policy. Flagged as a potential internal compromise; recommendation is to investigate and monitor the source host.

![IDS Alert 1 - SQL Injection](../screenshots/exercise-01/02-ids-alert-1-sql-injection.png)

---

### Step 3 — IDS Alert 2: RDP Brute Force

Source is external, destination is internal, severity Critical. Very low false-positive likelihood given an external IP attempting initial access. Remediation: block the source IP and check the destination server for compromise.

![IDS Alert 2 - RDP Brute Force](../screenshots/exercise-01/03-ids-alert-2-rdp-bruteforce.png)

---

### Step 4 — IDS Alert 3: Suspicious Network Activity

Internal-to-internal traffic, medium severity, allowed by policy. Flagged because unusual internal traffic outside normal patterns can indicate lateral movement. Remediation: investigate both internal hosts.

![IDS Alert 3 - Suspicious Activity](../screenshots/exercise-01/04-ids-alert-3-suspicious-activity.png)

---

### Step 5 — SIEM Alert 4: Login Failure (Splunk Enterprise Security)

Source `WindowsServer10`, user `Admin`, reason: invalid credentials. Risk of privilege escalation if repeated; false-positive potential is medium (could be a mistyped password). Remediation: enable MFA and monitor for repeated failures.

![SIEM Alert 4 - Login Failure](../screenshots/exercise-01/05-siem-alert-4-failed-login.png)

---

### Step 6 — SIEM Alert 5: Unauthorized Access Attempt

Source `FileServer`, user `JohnDoe`, restricted file accessed. Could be an inadvertent error. Remediation: verify the action with the user and review permissions.

![SIEM Alert 5 - Unauthorized File Access](../screenshots/exercise-01/06-siem-alert-5-unauthorized-file-access.png)

---

### Step 7 — SIEM Alert 6: Security Log Cleared

User `Unknown`, high criticality. Highly suspicious — could indicate hidden malicious activity. Remediation: immediate incident response to investigate the Domain Controller.

![SIEM Alert 6 - Log Cleared](../screenshots/exercise-01/07-siem-alert-6-log-cleared.png)

---

### Step 8 — Firewall Alert 7: Suspicious HTTPS Traffic (Fortinet FortiGate)

Destination is a public Google address, action allowed. Flagged as possibly indicating C2 (Command and Control) communication. Remediation: use a packet sniffer to analyze the traffic and block the destination if confirmed malicious.

![Firewall Alert 7 - Suspicious HTTPS](../screenshots/exercise-01/08-firewall-alert-7-suspicious-https.png)

---

### Step 9 — Firewall Alert 8: Unauthorized SMB Access Attempt

Blocked internal traffic, low false-positive potential since lateral SMB traffic is uncommon. Indicates potential internal malware propagation. Remediation: isolate the source host and scan for malware.

![Firewall Alert 8 - Unauthorized SMB Access](../screenshots/exercise-01/09-firewall-alert-8-unauthorized-smb.png)

---

### Step 10 — Firewall Alert 9: Possible DNS Tunneling + Clarifying Questions

Source internal, destination external IP, action blocked. High risk — DNS tunneling is a common data-exfiltration / covert-channel technique. Low false-positive potential. Remediation: investigate the source host for compromise. ChatGPT closes with up to three clarifying questions as instructed by the prompt.

![Firewall Alert 9 - DNS Tunneling + Clarifying Questions](../screenshots/exercise-01/10-firewall-alert-9-dns-tunneling-clarifying-qs.png)

---

## Outcome

This lab successfully interpreted a broad, AI-generated analysis of mixed security logs produced from a single, generalized prompt. The model correctly classified all nine events (three IDS, three SIEM, three firewall) but treated them under one undifferentiated analytical "lens," without adopting a specialist's context for each log type.
