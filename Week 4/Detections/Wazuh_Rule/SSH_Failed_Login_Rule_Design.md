# Custom Wazuh Rule Design – SSH Failed Login

## 1. Detection Objective

Identify failed SSH authentication attempts recorded in Linux authentication logs.

## 2. Detection Logic

```text
IF a Linux log contains "Failed password"

THEN identify it as an SSH authentication failure

GENERATE a security alert
```

## 3. Example Log

```text
Nov 15 21:30:00 ubuntu sshd[12345]:
Failed password for invalid user admin
from 192.168.144.128 port 45001 ssh2
```

This is an illustrative log entry, not an actual captured event.

## 4. Rule Configuration

| Field | Value |
|---|---|
| Rule ID | 100100 |
| Rule Level | 7 |
| Match | Failed password |
| Description | SSH authentication failure detected |
| MITRE ATT&CK | T1110 |

## 5. Security Importance

Repeated SSH authentication failures may indicate password guessing or unauthorized access attempts.

The rule can help SOC analysts identify suspicious authentication activity and investigate the source IP address and targeted account.

## 6. Expected Investigation

An L1 analyst should:

- Check the source IP address.
- Identify the targeted username.
- Review the timestamps.
- Check for repeated failures.
- Look for a successful login after the failures.
- Escalate suspicious activity when required.

## 7. Testing Status

This rule is a proposed example. It has not been deployed or tested using Wazuh Logtest.
