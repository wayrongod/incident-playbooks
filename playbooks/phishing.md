# Playbook: Phishing

## Goal

Identify phishing email, contain impact, and prevent spread.

## Triage

- get original email (`.eml`) and headers
- check sender, Reply-To, Return-Path
- check SPF/DKIM/DMARC
- inspect URLs and attachments
- check if other users received same message

## Containment

- block sender/domain/URLs if confirmed malicious
- remove similar emails from mailboxes
- reset password for affected user if credentials were entered
- revoke active sessions/tokens

## Evidence

- `.eml` copy
- message headers
- clicked URLs / redirect chain
- endpoint logs and proxy/DNS logs
- list of affected users

## Eradication / Recovery

- run AV/EDR scan on affected endpoints
- restore account access after password reset
- monitor for suspicious logins

## Lessons learned

- was detection rule triggered?
- can mail filter catch similar pattern?
- user awareness issue?
