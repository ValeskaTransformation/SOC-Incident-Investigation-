# SOC Analyst: SIEM Threat Detection & Investigation Lab

## Overview
A safe, portfolio-ready SOC investigation using fictional Windows Security event data and Splunk Search Processing Language (SPL). The scenario demonstrates authentication monitoring, brute-force detection, timeline analysis, and incident reporting.

**Environment:** Windows 11, Splunk Enterprise or Splunk Cloud, simulated CSV data  
**Scope:** Defensive analysis only. All identities, hosts, and IP addresses are fictional or reserved for documentation.

## Scenario
Northstar Financial's help desk reports unusual authentication activity involving the fictional account `j.smith`. The SOC analyst reviews Windows Security events to identify repeated failed logons, check for a later successful logon, and document what can and cannot be concluded from the available evidence.

## Repository contents
- `data/windows_security_events.csv` — simulated Windows Security events.
- `splunk/` — SPL searches for failed logons, brute-force patterns, successful logons, and a timeline.
- `documentation/detection_explanations.md` — explanation of the detections and limitations.
- `reports/incident_investigation_template.md` — reusable investigation report template.
- `screenshots/` — add your own screenshots of Splunk searches and results.

## Import the dataset into Splunk
1. Open Splunk Web.
2. Select **Add Data** → **Upload** and choose `data/windows_security_events.csv`.
3. Choose an index (for example, `main`) or create a dedicated index such as `soc_lab`.
4. Set the source type to `csv` (or create a CSV-based source type if your Splunk version requires it).
5. Confirm the CSV fields are extracted, then finish the import.
6. Open **Search & Reporting** and run the searches in `splunk/`.

If you use an index other than `main`, replace `index=main` in each search with your index name.

## Important field note
The dataset includes `EventCode`, `Account_Name`, `Source_Network_Address`, `ComputerName`, `TimeGenerated`, and `Activity`. Splunk may automatically extract CSV headers. If it does not, check the field extraction preview during upload.

## Key Windows event IDs
- **4625:** An account failed to log on.
- **4624:** An account successfully logged on.
- **4740:** A user account was locked out.

A failed logon alone does not prove an attack. Consider the account, source, timing, logon type, host, and surrounding events before drawing a conclusion.

## Suggested workflow
1. Run the failed-login search.
2. Run the brute-force pattern search and identify repeated attempts.
3. Check whether a successful logon followed the failures.
4. Build a timeline and correlate account, source, and host.
5. Complete the incident report with evidence, confidence, limitations, and recommendations.

## Portfolio evidence
Capture screenshots showing:
- Imported dataset and extracted fields.
- Failed logon results.
- Aggregated failed attempts by source and account.
- Authentication timeline.
- Completed incident report (redact anything personal).

## Disclaimer
This is a simulated educational lab. It does not use real employee data, real credentials, or live attack traffic. Findings should be described as simulated observations, not as a real-world incident.
