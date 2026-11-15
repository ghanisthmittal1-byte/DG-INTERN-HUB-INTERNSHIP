# Wazuh Custom Rule – Implementation Status

## Objective

The objective of this section was to understand Wazuh custom detection rules and how they can be used to identify suspicious security activities.

## Implementation Scope

Splunk Enterprise was selected as the primary SIEM for full practical implementation because of available hardware resources.

Wazuh architecture, agents, decoders, rules and detection concepts were covered in the theoretical documentation.

A Wazuh Manager was not deployed during this week's practical work.

## Planned Custom Detection

The proposed custom rule focuses on detecting failed SSH authentication attempts.

| Field | Details |
|---|---|
| Detection Name | SSH Authentication Failure |
| Rule ID | 100100 |
| Proposed Severity | 7 |
| Log Source | Linux SSH authentication logs |
| Detection Pattern | Failed password |
| MITRE ATT&CK | T1110 – Brute Force |

## Testing Status

- Custom rule XML prepared as an example.
- Wazuh Manager installation: Not completed.
- Rule deployment: Not completed.
- `wazuh-logtest`: Not executed.
- Actual Wazuh alert: Not generated.

## Conclusion

The Wazuh custom-rule structure and testing procedure were studied and documented. The example rule is retained as a proposed implementation for future testing on a Wazuh Manager.
