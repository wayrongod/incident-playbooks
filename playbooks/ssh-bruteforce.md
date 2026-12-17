# Playbook: SSH Brute Force

## Goal

Detect and stop brute-force attempts against SSH.

## Triage

- confirm source IP(s) and targeted accounts
- check number of failed attempts and time window
- check for successful login after failures
- review `/var/log/auth.log` or SIEM alerts

## Containment

- block source IP at firewall
- disable compromised account if login succeeded
- enforce MFA/key auth where possible

## Evidence

- auth logs
- SIEM alert details
- source IP, username, timestamps
- firewall changes

## Eradication / Recovery

- reset credentials for affected account
- review authorized_keys
- check for persistence (new users, cron, ssh keys)

## Prevention

- disable password auth
- use fail2ban
- restrict SSH by network
- alert on "success after many failures"
