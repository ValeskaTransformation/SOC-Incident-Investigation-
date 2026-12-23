## Final SOC Investigation Assessment

### Incident Summary
The investigation identified suspicious authentication activity involving the account `j.smith`.

### Key Findings
- Five unique failed login attempts originated from `10.10.20.15`.
- One successful network logon (Event ID 4624) followed the failed attempts.
- One account lockout event (Event ID 4740) was identified.
- One additional failed login attempt originated from `10.10.20.99`.
- The successful login used Logon Type 3, indicating a network logon.

### Additional Security Checks
The following event searches returned no results in the available dataset:
- 4688 — Process creation
- 4720 — User account creation
- 4728 — Security group membership change
- 4104 — PowerShell script block logging
- 1102 — Security audit log cleared

These results indicate that the corresponding activity could not be verified from the available logs. They do not prove that the activity did not occur.

### SOC Analyst Assessment
The sequence of repeated failed logins followed by a successful login and an account lockout is suspicious and warrants further investigation. However, the available evidence does not independently confirm account compromise.

### Recommended Actions
1. Validate whether `10.10.20.15` and `10.10.20.99` are authorized devices.
2. Confirm with the account owner whether the successful login was legitimate.
3. Review endpoint and domain controller logs for activity after authentication.
4. Examine the account lockout details and identify the actual caller computer.
5. Preserve relevant logs and escalate if unauthorized access is confirmed.

### Conclusion
This investigation demonstrates how a SOC analyst uses Splunk and Windows Security Event IDs to identify suspicious authentication patterns, correlate events, assess evidence gaps, and recommend appropriate follow-up actions.

## Investigation Limitations and Lessons Learned

### Investigation Limitations
- The available dataset contained simulated Windows Security events rather than a complete production environment.
- Process creation and PowerShell activity could not be verified because the relevant events were not available.
- The source IP addresses require validation against authorized device records.
- Additional endpoint and domain controller logs would be needed to establish whether unauthorized activity occurred after authentication.

### Lessons Learned
- Repeated failed logins can indicate suspicious authentication activity.
- A successful login following failed attempts deserves additional investigation.
- Event IDs 4624, 4625, and 4740 help analysts correlate authentication activity.
- Missing logs represent an evidence gap, not proof that suspicious activity did not occur.
- A SOC analyst should document findings objectively and recommend follow-up actions based on available evidence.

### Final Project Outcome
This lab provided hands-on practice using Splunk Search Processing Language (SPL), Windows Security Event IDs, event correlation, incident documentation, and evidence-based security analysis.
