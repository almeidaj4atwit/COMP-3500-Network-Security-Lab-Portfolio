# Lab 2 — LAN/DMZ Segmentation & DNS Rules

This lab is where the network stopped being one flat trust zone. The goal was to treat
the DMZ as a genuinely less-trusted segment — one that can offer services outward but
can't freely reach back into the LAN — and to lock down exactly how DNS traffic is
allowed to move between LAN, DMZ, and the internet.

## What I did
- Cloned the LAN client to create a second client on the DMZ interface, with its own MAC
  address, to represent a DMZ-hosted service.
- Tested and compared reachability in every direction (firewall↔LAN, firewall↔DMZ,
  LAN→DMZ, DMZ→LAN) and reasoned through why LAN→DMZ access is normal (internal users
  reaching a published service) while DMZ→LAN access is a real risk (a compromised DMZ
  host probing the trusted network) and should stay blocked unless explicitly needed.
- Enabled logging on the test rules so blocked and allowed ICMP traffic both showed up
  in OPNsense's Reporting view, to actually prove a rule was doing what it claimed to do
  rather than just assuming it.
- Built the full DNS rule set required for the assignment (see table below).

## Result
The finished rule set enforces a textbook "hub" DNS architecture: internal clients never
talk to the internet for DNS directly, zone transfers are locked to the two specific DNS
servers that need them, and the internet can't initiate a zone transfer or use the DMZ
server as an open recursive resolver. This is the same logic that keeps a real
organization's internal network architecture from leaking out through its DNS
infrastructure.

## DNS rule set (as configured)
| # | Source | Destination | Port / Type | Action | Purpose |
|---|---|---|---|---|---|
| 1 | LAN clients | DMZ DNS server | 53 (query) | Allow | LAN may only resolve through the DMZ server, never the internet directly |
| 2 | LAN clients | Internet (any DNS) | 53 | Block | Prevents LAN clients bypassing the internal resolver |
| 3 | LAN DNS server | DMZ DNS server | 53 (zone transfer, AXFR) | Allow | Zone transfers restricted to the one trusted peer |
| 4 | DMZ DNS server | LAN DNS server | 53 (zone transfer, AXFR) | Allow | Return path for the same trusted transfer |
| 5 | DMZ DNS server | Any (recursive clients) | 53 | Allow | DMZ server resolves recursively on clients' behalf |
| 6 | Internet | DMZ DNS server | 53 (zone transfer, AXFR) | Block | No zone transfers accepted from the internet |
| 7 | Internet | DMZ DNS server | 53 (query) | Allow | DMZ server still answers ordinary public lookups |

## Evidence
| | |
|---|---|
| ![DNS rule](images/img01.png) | An example rule allowing LAN clients to query only the designated DMZ DNS server, with logging enabled for verification. |
| ![Full rule set](images/img02.png) | The completed DNS/segmentation rule set: LAN-to-DMZ DNS queries, zone transfers restricted to the LAN/DMZ DNS pair in both directions, recursive queries, and WAN-facing rules blocking inbound zone transfers while still answering ordinary lookups. |
