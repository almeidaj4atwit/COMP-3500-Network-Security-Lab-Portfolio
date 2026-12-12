# COMP 3500 — Network Security Lab Portfolio

A hands-on portfolio of 9 network security labs built around **OPNsense**, progressing
from a bare firewall deployment to segmentation, a commercial-grade next-generation
firewall module, signature-based intrusion detection (including custom-written
signatures), transparent DNS redirection, an offensive man-in-the-middle exercise, and
the first phase of a site-to-site VPN.

Full narrative writeup with every screenshot: [`portfolio/COMP3500_Network_Security_Lab_Portfolio.pdf`](portfolio/COMP3500_Network_Security_Lab_Portfolio.pdf).
Each lab below also has its own folder with a focused README, evidence images, and —
where the lab produced one — the actual configuration/rule files used.

## Labs

| # | Lab | What it covers |
|---|---|---|
| 0 | [Initial Firewall Deployment](labs/lab0-initial-deployment/) | OPNsense install, LAN/DMZ/WAN addressing, DHCP, routing/NAT to the internet |
| 1 | [Firewall Rule Fundamentals](labs/lab1-firewall-fundamentals/) | Aliases, rule ordering, scoped SSH management access |
| 2 | [LAN/DMZ Segmentation & DNS](labs/lab2-segmentation-dns/) | Cross-segment reachability testing, a full DNS query/zone-transfer rule set |
| 3 | [Next-Generation Firewall (Zenarmor)](labs/lab3-ngfw-zenarmor/) | App Control, Web Control, deep packet inspection, before/after proofs |
| 4 | [IDS/IPS with Suricata](labs/lab4-ids-ips-suricata/) | Inline IPS mode, community rule sets (Feodo, SSL blacklists, URLhaus) |
| 5 | [Custom Suricata Rules for Nmap Detection](labs/lab5-custom-suricata-rules/) | 16 hand-written Suricata signatures across two rule sets — **includes the actual `.rules` files** |
| 6 | [DNS Port Forwarding](labs/lab6-dns-port-forwarding/) | Transparent NAT-based DNS redirection, verified with before/after traceroutes |
| 7 | [ARP Cache Poisoning & DNS Spoofing](labs/lab7-arp-dns-poisoning/) | Offensive lab: Ettercap MITM, credential capture, DNS spoofing |
| 8 | [Site-to-Site VPN — Foundation Phase](labs/lab8-vpn-foundation/) | Splitting one OPNsense VM into two independently-addressed firewall "sites" |

## Why this portfolio is structured this way

Every lab folder follows the same pattern: **what I did**, **the result** (or, where a
lab didn't fully work, **what actually happened** — documented honestly rather than
staged), and the supporting evidence. Two labs (4 and 5) didn't go entirely to plan —
a community rule set that wouldn't finish installing, and custom signatures that loaded
correctly but didn't fire on the test traffic. Both are reported as real troubleshooting
outcomes rather than smoothed over, because recognizing *why* something didn't work is
itself a core skill this coursework was building.

## Skills demonstrated
Firewall rule design and aliasing · network segmentation (LAN/DMZ/WAN) · DNS
architecture and zone-transfer security · next-generation firewall / deep packet
inspection (Zenarmor) · IDS/IPS deployment and tuning (Suricata) · writing custom
Suricata signatures from raw packet characteristics · NAT-based traffic redirection ·
offensive security fundamentals (ARP poisoning, DNS spoofing, credential capture via
Ettercap) · VirtualBox-based multi-VM lab environments
