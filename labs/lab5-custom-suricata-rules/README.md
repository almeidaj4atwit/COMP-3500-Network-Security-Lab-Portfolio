# Lab 5 — Custom Suricata Rules for Nmap Scan Detection

Community rule sets catch known malware, but they don't necessarily catch
reconnaissance. This lab was about writing my own Suricata signatures from first
principles, based on the specific, often unusual packet patterns that different Nmap
scan types produce.

The actual rule files I wrote and loaded onto the firewall are in [`rules/`](rules/):
[`local-partA.rules`](rules/local-partA.rules) and
[`local-partB.rules`](rules/local-partB.rules).

## What I did
- Wrote a first set of **six custom rules** ([Part A](rules/local-partA.rules)) in
  Suricata's `local.rules` file to detect: a SYN stealth scan (by its SYN-only flag and
  a telltale 1024-byte TCP window), an XMAS scan (FIN+PSH+URG flags set together, a
  combination no legitimate host sends), a FIN scan, a NULL scan (no flags at all), a
  high-rate UDP scan, and basic OS fingerprinting via an unusually low TTL.
- Loaded the rules onto the OPNsense firewall, confirmed all six appeared correctly in
  the Intrusion Detection rules list, and ran the matching Nmap scans (`-sS`, `-sX`,
  `-sN`, `-sF`) against the firewall from the Kali client to generate real matching
  traffic.
- Wrote a second, more advanced **ten-rule set** ([Part B](rules/local-partB.rules))
  using Suricata's `threshold` and `flow` tracking options to detect SYN scans,
  3-way-handshake (connect) scans, ACK scans, fragmented scans, UDP port scans across a
  defined port list, and connections to a common reverse-shell port (4444) for both TCP
  and UDP.
- Re-ran the corresponding Nmap scans (`-sS`, `-sA`, `-sU`) against the firewall to
  generate traffic for the expanded rule set, and checked the Suricata rules table and
  Alerts tab after each run.

## What actually happened
The rules themselves were correctly written and loaded — both the six-rule and ten-rule
sets show up exactly as intended in OPNsense's Intrusion Detection → Rules tab, and the
Nmap scans ran successfully against the firewall from Kali. Where this lab came up short
was the actual detection: after both rounds of scanning, the Alerts tab showed "No
results found" rather than the expected matches. That's a real, useful troubleshooting
data point — it points at either an interface/inspection-mode mismatch (the signatures
were loaded but Suricata may not have been inspecting the right interface or direction
for scan traffic aimed at the firewall itself) or a flow-tracking nuance in how Suricata
evaluates stateless scan packets, rather than a failure to write correct rule syntax.

## Evidence
| | |
|---|---|
| ![local.rules via cat](images/img01.png) | The custom Nmap-detection rules written to Suricata's local.rules file, confirmed via `cat` on the firewall console. |
| ![Part A loaded](images/img02.png) | The first rule set (six signatures) showing up correctly in OPNsense's Intrusion Detection rules table. |
| ![Scans run](images/img03.png) | Nmap SYN, XMAS, NULL, and FIN scans run from the Kali client against the OPNsense firewall to generate matching traffic for the first rule set. |
| ![Part B loaded](images/img04.png) | The expanded, ten-rule Part B signature set loaded and visible in the same rules table. |
| ![Scans round 2](images/img05.png) | A second round of Nmap SYN, XMAS, ACK, and UDP scans run against the firewall to generate traffic for the expanded rule set. |
| ![No alerts](images/img06.png) | The Suricata Alerts tab after the second round of scanning — no alerts fired, documented honestly as the lab's actual outcome. |
