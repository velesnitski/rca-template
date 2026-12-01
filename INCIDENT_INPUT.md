# Incident Input Data

Fill in the sections below with your incident data. The more detail you provide, the better the RCA analysis will be. Delete any sections that don't apply.

> **Important:** Sanitize all data before sharing — remove real names, IPs, credentials, and customer PII. Use roles (e.g., "DevOps Engineer A") instead of names.

---

## Incident Summary

**One-line description:**
<!-- e.g., "Payment processing was down for 2 days after server restart" -->

**Severity:** Critical / High / Medium / Low

**Business Impact:**
<!-- e.g., "~2 days of lost revenue through website purchases" -->

---

## Timeline

Fill in what you know. Approximate times are fine.

| When | What happened | Who was involved |
|------|--------------|-----------------|
| <!-- date/time --> | <!-- event --> | <!-- role --> |
| | | |
| | | |
| | | |
| | | |

**When did the incident START?**
<!-- date/time + what triggered it -->

**When was it DETECTED?**
<!-- date/time + how/by whom -->

**When was it RESOLVED?**
<!-- date/time + what fixed it. If it is still open, write "ongoing" — an RCA can be started before the fix. -->

**Fixes released so far and what each one changed:**
<!-- e.g. "v2.3 (date): moved X to Y — metric Z did not recover". Note whether each fix was
     checked under the affected users' real conditions or only in a test environment. -->

**Detection gap:**
<!-- How long between start and detection? -->

**Time reference of each source:**
<!-- e.g. "tool logs: UTC · chat: local UTC+2 · host clocks: unknown". Needed to compute intervals correctly — mixed sources are the usual case. -->

---

## What Changed

What changed in the system before the incident? Check all that apply:

- [ ] Code deployment
- [ ] Infrastructure change (server restart, migration, scaling)
- [ ] Configuration change (DNS, firewall, load balancer)
- [ ] Third-party service change
- [ ] Scheduled maintenance
- [ ] Unplanned outage (power, network, hosting)
- [ ] Other: ___

**Details of the change:**
<!-- What specifically was changed and why? -->

---

## Communication Log

Paste or summarize relevant chat threads, emails, or call notes. This is critical for understanding detection gaps and response times.

### Thread 1
<!--
Format:
[timestamp] Role/Person: message
[timestamp] Role/Person: message
-->

### Thread 2 (if applicable)
<!--
[timestamp] Role/Person: message
-->

---

## Technical Evidence

### Logs / Commands / Output
```
<!-- Paste relevant logs, command output, error messages -->
<!-- Remove any sensitive data (IPs, passwords, tokens) -->
```

### System State
<!-- What was the state of the system when the problem was found? -->
<!-- e.g., container status, service health, error rates -->

### Configuration
<!-- Any relevant config that contributed to the issue -->
<!-- e.g., missing restart policy, wrong environment variable -->

---

## Alerts and Monitoring

**What alerts fired?**
<!-- List alerts that triggered, or state "none" -->

**What alerts SHOULD have fired but didn't?**
<!-- What monitoring gap allowed this to go undetected? -->

**Existing monitoring in place:**
<!-- What monitoring/alerting exists for this system? -->

**Did any control see the problem BEFORE a human did?**
<!-- A scan, report, or alert that fired earlier than the detection time above.
     When did it fire, what severity did it assign, and when did a human first read it?
     This is usually where the detection gap is explained. -->

**Was any finding repeated without anyone acting on it?**
<!-- A recurring report line, a digest item, an alert a bot marked "already alerting".
     How many times, over how many days? -->

**At what level did the impact land, and did any control look at that level?**
<!-- e.g. "impact: one region / one customer tier; alerts: per host only" -->

---

## Baseline and Control

**Normal level of the affected metric, and the window it was measured over:**
<!-- e.g. "daily revenue, average of the 14 days before the trigger" -->

**An unaffected peer to compare against:**
<!-- a neighbouring region, another platform, the same period last month -->

**Known confounders in the same window:**
<!-- partner outages, campaigns, releases, seasonality -->

---

## Disputed Facts

Where participants disagree on what happened or how bad it was, record each position with its evidence rather than choosing one. The analysis will keep these as open questions until evidence settles them.

| Question | Position A (evidence) | Position B (evidence) | What would settle it |
|----------|----------------------|----------------------|----------------------|
| <!-- e.g. "Was data exfiltrated?" --> | | | <!-- e.g. "egress graph for the period" --> |

---

## People and Roles

| Role | What they did | What was expected |
|------|--------------|-------------------|
| <!-- e.g., DevOps Engineer A --> | <!-- what they actually did --> | <!-- what should have happened --> |
| | | |
| | | |

---

## Previous Incidents

Has something similar happened before?

- [ ] Yes — describe: ___ (what was concluded then, and was a preventive action filed?)
- [ ] No
- [ ] Unknown

---

## Context and Assumptions

**Architecture notes:**
<!-- Brief description of the system architecture relevant to this incident -->

**Deployment process:**
<!-- How are changes deployed? CI/CD? Manual? -->

**Team structure:**
<!-- Who is responsible for what? Is there an on-call rotation? -->

---

## Proposed Narrative (if any)

If your team already has a theory about what happened and who is responsible, write it here. The AI will validate or challenge this narrative.

<!-- e.g., "Management believes QA should have caught this earlier" -->

---

## Questions for Analysis

What specific questions do you want the RCA to answer?

1. <!-- e.g., "Was firing QA the right response?" -->
2. <!-- e.g., "What monitoring would have prevented this?" -->
3.
