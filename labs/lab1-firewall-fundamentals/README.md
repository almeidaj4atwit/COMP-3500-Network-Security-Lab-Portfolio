# Lab 1 — Firewall Rule Fundamentals

With the network up, this lab focused on the basic unit of everything that follows: the
firewall rule itself — what it matches on, how rule order matters, and how to scope
access tightly instead of leaving a network wide open.

## What I did
- Confirmed the LAN client's addressing and default route, and verified basic
  connectivity to the firewall's gateway address.
- Built a reusable alias (`LAB1_REMOTE_IPS`) containing a specific set of three host
  addresses, instead of hard-coding IPs into individual rules.
- Wrote a firewall rule that only allows SSH (TCP/22) access to the firewall itself
  from that named alias, rather than opening management access to the whole LAN or the
  internet.
- Reviewed the full LAN rule set afterward to confirm the new rule took effect in the
  right position relative to the existing 32 rules, since OPNsense (like most stateful
  firewalls) evaluates rules top-down and stops at the first match.

## Result
This established the pattern used for the rest of the semester: use aliases to keep
rules maintainable and readable, scope access to the smallest group of hosts that
actually need it, and always double check the resulting rule table rather than assuming
a saved rule behaves the way it was intended to.

## Rule logic (as configured)
```
Alias LAB1_REMOTE_IPS = { <3 specific host addresses> }

Rule:  Pass  TCP  Source: LAB1_REMOTE_IPS  Destination: This Firewall  Port: 22 (SSH)
       (implicit deny below covers everything/everyone else)
```

## Evidence
| | |
|---|---|
| ![Alias](images/img01.png) | A firewall alias (LAB1_REMOTE_IPS) grouping the specific remote hosts allowed management access. |
| ![SSH rule](images/img02.png) | The firewall rule restricting inbound SSH (port 22) to the firewall itself to only the hosts in that alias. |
| ![Rule table](images/img03.png) | The LAN interface rule table (32 entries) confirming the new rule saved correctly alongside the existing rule set. |
