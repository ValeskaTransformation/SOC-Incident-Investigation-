# Detection explanations

## 1. Failed logon detection
**Search:** `failed_login_detection.spl`  
Filters for Windows Security Event ID 4625 and displays the account, source address, target computer, logon type, and failure reason.

## 2. Repeated failed logons
**Search:** `brute_force_detection.spl`  
Groups failed logons by account and source address, then highlights groups with five or more failures. This threshold is a lab demonstration, not a universal policy. Repeated failures may result from a mistyped password, stale saved credentials, a misconfigured service, or malicious activity.

## 3. Failed and successful authentication
**Search:** `successful_login_investigation.spl`  
Identifies account/source/host combinations that have both failed and successful logons in the imported dataset. Correlation is a lead for investigation; it does not prove that the successful logon was caused by an attacker.

## 4. Authentication timeline
**Search:** `suspicious_activity_timeline.spl`  
Places 4624, 4625, and 4740 events in chronological order to support an investigation narrative.

## Interpretation cautions
- Event ID 4624 means a logon succeeded; it is not inherently suspicious.
- Event ID 4625 means a logon failed; it is not proof of brute force by itself.
- Event ID 4740 indicates an account lockout.
- The source address and logon type are important context. This lab uses simplified, simulated records.
- Validate findings against endpoint, identity-provider, VPN, and network telemetry before making operational decisions.
