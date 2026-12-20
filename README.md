# One alert, followed through

Security+ (SY0-701) notes, day 26. The topic is monitoring, logging and detection. Instead of listing the terms, this follows a single alert from the raw log line to the analyst's decision and the change to the rule afterwards.

The user name, the address and the country are made up.

## The raw line

One line from the VPN log:

2026-03-14 02:11:07 auth.success user=arivera src=203.0.113.44 country=NL mfa=push

On its own it is nothing much. A login that succeeded, from a country this user has never worked from, at two in the morning.

## Why the SIEM picked it up

A SIEM collects logs from many systems and matches them against rules. It does not see the network, it only sees what was shipped to it.

Here the rule is a correlation, not one line: a successful login from a country this user has not used in 90 days, followed within ten minutes by access to the finance share. Two lines, joined on the user name and on the time.

## Time sync, the boring part that breaks everything

That join only works if both systems agree on the time. Ten minutes of clock drift and the correlation either never fires or fires on the wrong pair of events.

That is why NTP turns up in this chapter. It is not a detail, it is the thing that makes correlation possible at all.

## The analyst's decision

Three options, and the exam wants all three:

- True positive: it is an attack, escalate to incident response.
- False positive: benign, close it, write down why.
- Benign true positive: the rule fired correctly and the activity is allowed, for example a travelling employee on the corporate VPN. This is the one people forget.

Here the analyst calls the user, who is asleep at home and did not log in. True positive, escalate.

## What happens to the rule afterwards

If the alert had been the travelling employee, the fix is not to delete the rule. It is to add context: known travel, an enrolled device, a conditional access policy. That is tuning. Silencing it is how a real detection gets lost.

## SIEM and SOAR are not the same thing

- SIEM collects, correlates and alerts. It tells you something happened.
- SOAR runs the playbook and does the boring steps, like disabling an account or opening a ticket.

Exam phrasing: SIEM detects, SOAR responds.

## Hunting against waiting

Detection is waiting for the rule to fire. Threat hunting is going looking for what no rule covers yet, usually starting from a hypothesis: if someone used this technique, what would I see? A good hunt ends with a new detection rule.

## Two numbers worth knowing

- MTTD: mean time to detect, from the event to somebody noticing.
- MTTR: mean time to respond or repair, from noticing to fixed.

Both are the reason for all of this. A perfect detection that nobody looks at for a week still has a bad MTTD.

## What the exam asks

- A SIEM correlates across sources, it does not replace the sources.
- Time sync is what makes correlation possible.
- Benign true positive is a real answer, not a dodge.
- SOAR automates response steps, SIEM detects.
- Hunting is proactive, alerting is reactive.

Which log source would catch which behaviour is in log-sources.md.
