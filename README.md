# SOC-Incident-Investigation-
# SOC Incident Investigation Report

**Case ID:** SOC-001  
**Organization:** Northstar Financial (Simulated)  
**Investigator:** SOC Analyst  
**Incident Type:** Suspicious Authentication Activity  
**Severity:** Medium — Pending Further Investigation  
**Status:** Investigation in Progress

### 1. Executive Summary

During a review of Windows Security logs in Splunk, multiple unsuccessful authentication attempts were identified against the fictional user account `j.smith`.

Five failed login attempts originated from source IP address `10.10.20.15`, followed by a successful authentication event.

Additional activity included an account lockout and another failed authentication attempt.

The pattern is consistent with potential password-guessing activity and requires further investigation.

### 2. Evidence Collected

| Evidence | Finding |
|---|---|
| Source IP | 10.10.20.15 |
| Target account | j.smith |
| Failed logins | 5 |
| Successful login | 1 |
| Account lockout | 1 |
| Additional failed login | 1 |
| Windows Event IDs | 4624, 4625, 4740 |

### 3. Analysis

The authentication records indicate repeated failed login attempts followed by successful authentication.

The account was subsequently locked out, suggesting continued authentication problems.

The available evidence raises suspicion of possible password guessing or compromised credentials. However, malicious activity has not been confirmed.

### 4. Recommended Actions

1. Verify whether the successful login was authorized.
2. Review the user's normal login history.
3. Investigate the originating workstation.
4. Review additional authentication and endpoint logs.
5. Follow organizational procedures for account security and containment if compromise is confirmed.

### 5. Conclusion

The investigation identified suspicious authentication behavior involving account `j.smith`.

Further correlation with endpoint and identity telemetry is necessary to determine whether this activity represents malicious behavior or legitimate user activity.

**Final Assessment:** Suspicious authentication activity identified; compromise not confirmed.

**Tools Used:** Splunk Enterprise, SPL, Windows Security Event Logs.


### 6. Successful Authentication Analysis

A successful authentication event (Windows Event ID 4624) was identified at approximately 09:03.

The event involved the same account (`j.smith`) and source IP address (`10.10.20.15`) associated with the earlier failed authentication attempts.

The recorded Logon Type was 3, indicating network authentication.

This correlation increases the investigative significance of the activity. However, it does not independently establish unauthorized access.

Additional review of endpoint telemetry, account activity, and network authentication records is recommended.

### 7. Authentication Event Correlation

The investigation identified three Windows Security Event IDs associated with the suspicious authentication activity:

- Event ID 4625: Failed logon attempts.
- Event ID 4624: Successful network authentication.
- Event ID 4740: Account lockout.

The events were associated with the fictional account `j.smith` and source IP address `10.10.20.15`.

The sequence of repeated authentication failures, subsequent successful authentication, and later account lockout warrants additional investigation.

The analyst recommends examining the affected workstation, reviewing the successful authentication session, and correlating domain controller and endpoint security logs.

**Assessment:** Potential credential-related security incident. Unauthorized access remains unconfirmed.
