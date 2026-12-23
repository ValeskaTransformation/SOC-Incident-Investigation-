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

### Process Creation Log Analysis

A search for Windows Security Event ID 4688 returned zero results in the available Splunk dataset.

Event ID 4688 records process creation activity. Because these events were not available, process execution following the successful authentication could not be verified.

**Recommendation:** Collect additional endpoint telemetry, including process creation events, command-line details, and EDR records, to determine whether suspicious processes executed after authentication.

### User Account Creation Analysis

A Splunk search for Windows Security Event ID 4720 returned zero results.

Event ID 4720 records the creation of a new user account. No account creation activity could be verified using the available dataset.

**Recommendation:** Review additional Windows Security logs, Active Directory audit records, and account management activity to identify any unauthorized account creation.

### PowerShell Activity Analysis

A Splunk search for Windows PowerShell Event ID 4104 returned zero results.

The available dataset did not contain PowerShell script block logging records. Therefore, PowerShell execution and script contents could not be verified.

**Recommendation:** Enable appropriate PowerShell logging and collect endpoint telemetry for future investigations.

## Final SOC Investigation Assessment

### Incident Summary

The investigation identified suspicious authentication activity involving the account `j.smith`.

Splunk analysis revealed five unique failed login attempts from source IP `10.10.20.15`, followed by one successful network logon. An account lockout event was also recorded.

An additional failed login attempt originated from `10.10.20.99`.

### Security Findings

- Event ID 4625: Repeated failed authentication.
- Event ID 4624: Successful network authentication.
- Event ID 4740: Account lockout.
- Event ID 4688: No process creation records available.
- Event ID 4720: No user account creation records available.
- Event ID 4728: No global security group addition records available.
- Event ID 4104: No PowerShell script block records available.
- Event ID 1102: No Security audit log clearing records available.

### Analyst Assessment

The authentication pattern is suspicious and warrants further investigation. However, the available evidence does not establish whether the successful login was authorized or malicious.

### Recommended Actions

1. Validate the source IP addresses and associated workstations.
2. Confirm the legitimacy of the successful login with the account owner.
3. Review additional endpoint and domain controller logs.
4. Investigate the account lockout details.
5. Preserve relevant security logs for further analysis.

### Conclusion

This investigation demonstrates the use of Splunk to identify, correlate, and document suspicious Windows authentication activity while recognizing evidence limitations and avoiding unsupported conclusions.
