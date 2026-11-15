# Wazuh Logtest – Testing Procedure

## Objective

Understand how `wazuh-logtest` verifies custom rules against sample security logs.

## Procedure

On a system with Wazuh Manager installed:

### Step 1 – Open the custom rules file

```bash
sudo nano /var/ossec/etc/rules/local_rules.xml
```

### Step 2 – Add the custom rule

Use the proposed SSH authentication failure rule with ID 100100.

### Step 3 – Start Wazuh Logtest

```bash
sudo /var/ossec/bin/wazuh-logtest
```

### Step 4 – Submit the sample SSH log

```text
Nov 15 21:30:00 ubuntu sshd[12345]: Failed password for invalid user admin from 192.168.144.128 port 45001 ssh2
```

### Step 5 – Review the output

Wazuh Logtest displays three main phases:

1. Pre-decoding.
2. Decoding.
3. Rule matching.

If the example rule is loaded and matches, the rule-matching phase should identify rule ID 100100 and its configured level.

### Step 6 – Restart Wazuh Manager

After testing, restart the manager to apply rule changes for live event analysis:

```bash
sudo systemctl restart wazuh-manager
```

## Actual Testing Status

Not executed because Wazuh Manager was not installed during this week's practical implementation.

## Evidence

No Wazuh Logtest screenshot is claimed for this exercise.
