# SOC Incident Investigation & SIEM Threat Detection Lab

## Project Overview

This hands-on cybersecurity project demonstrates a Security Operations Center (SOC) investigation using Splunk Enterprise and simulated Windows Security Event Logs.

The objective was to investigate suspicious authentication activity, identify patterns of failed logins, correlate successful logins with account lockouts, and document findings using a structured incident response process.

## Tools & Technologies

- Splunk Enterprise
- Windows 11
- Windows Security Event Logs
- Search Processing Language (SPL)
- GitHub

## Investigation Scenario

A simulated Windows environment generated repeated authentication failures involving the account `j.smith`.

The investigation focused on:

- Repeated failed login attempts.
- A subsequent successful network logon.
- An account lockout event.
- Additional authentication activity from another source IP address.

## Key Findings

| Windows Event ID | Description | Significance |
|---|---|---|
| 4625 | Failed logon | Identified unsuccessful authentication attempts |
| 4624 | Successful logon | Identified a successful network logon |
| 4740 | Account locked out | Identified an account lockout event |

### Investigation Results

- Five unique failed login events from `10.10.20.15`.
- One successful network logon from `10.10.20.15`.
- One account lockout event recorded on `NSF-DC-01`.
- One additional failed login from `10.10.20.99`.

**Important:** The dataset contains duplicated records for data-quality validation. Findings above reflect unique events rather than raw duplicated rows.

The activity was suspicious and warranted further investigation. The simulated evidence does not establish that an account was compromised.

## Splunk Detection Queries

The project includes SPL searches for:

1. Failed login detection.
2. Repeated authentication failure analysis.
3. Successful login correlation.
4. Suspicious authentication activity timelines.

See the [`splunk`](splunk/) folder for the queries.

## Incident Investigation Report

The investigation report documents:

- Executive summary.
- Authentication event analysis.
- Timeline of suspicious activity.
- Findings and limitations.
- Recommended follow-up actions.

See [`reports/incident-investigation.md`](reports/incident-investigation.md).

## Skills Demonstrated

- SIEM log analysis
- Windows Event ID investigation
- Authentication threat detection
- SPL search development
- Security event correlation
- Incident documentation
- Evidence-based investigation
- Security operations analysis

## Project Structure

```text
SOC-Incident-Investigation/
├── data/
├── splunk/
├── reports/
├── documentation/
└── screenshots/
```

## Disclaimer

This project uses fictional, simulated security events for educational and portfolio purposes. No real organization, user account, or security incident is represented.

---

**Author:** Cybersecurity Portfolio Project  
**Focus:** SOC Operations | SIEM | Threat Detection | Incident Investigation
