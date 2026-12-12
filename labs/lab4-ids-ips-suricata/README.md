# Lab 4 — Intrusion Detection & Prevention (Suricata)

This lab moved from filtering known applications to detecting malicious traffic by
signature. Suricata was installed as OPNsense's IDS/IPS engine, configured to run inline
on the LAN interface so it could actually drop matching traffic, not just log it.

## What I did
- Disabled Zenarmor/Sensei first, since it and Suricata can't share the same
  packet-inspection resources, then disabled hardware checksum/segmentation/offloading
  on the WAN interface so Suricata could see every packet correctly.
- Installed Suricata, enabled **IPS (inline, not just monitor) mode** and promiscuous
  mode, and confirmed the engine was running as a system service from the OPNsense
  dashboard.
- Downloaded and enabled community rule sets from abuse.ch (Feodo Tracker, SSL
  Fingerprint Blacklist, SSL IP Blacklist, and URLhaus), and changed the action on the
  URLhaus rule set from the default "alert" to "drop" so it would actually block rather
  than just log matches.
- Scheduled a recurring rule-update job so the signature sets stay current automatically.
- Tried to validate the URLhaus rules by browsing from the Kali client to several
  known-malicious test URLs from urlhaus.abuse.ch, and tested the EICAR antivirus test
  file (a harmless standard string used to safely test malware detection) via `curl`.

## What actually happened
Not everything in this lab went to plan, and that's documented honestly rather than
faking screenshots that didn't exist. The Feodo Tracker, SSL Fingerprint, and SSL IP
Blacklist rule sets installed and enabled correctly, and a working "drop" policy was
configured for URLhaus. But after repeated attempts, the URLhaus rule set itself would
not finish installing in OPNsense — it stayed listed as "not installed" even after
several rounds of Download & Update. Because that specific rule set never actually
loaded, Suricata had nothing to match the malicious test URLs against, so the requested
screenshots of blocked traffic for that part couldn't be produced. Separately, the EICAR
test string downloaded successfully over `curl`, but the Suricata Alerts tab showed no
matching alert for it.

## Evidence
| | |
|---|---|
| ![Topology](images/img01.png) | Network topology for the IDS/IPS lab, with Suricata running inline on the path between clients and the internet. |
| ![Feodo rules](images/img02.png) | OPNsense's Intrusion Detection rules tab, confirming the Feodo Tracker signatures loaded and are enabled. |
| ![No EICAR alert](images/img03.png) | The Suricata Alerts tab showing no results for the EICAR test — an honest record of the outcome, not a staged success. |
| ![EICAR curl](images/img04.png) | The EICAR test string successfully downloaded via curl on the Kali client, confirming the request itself reached its target. |
| ![URLhaus stuck](images/img05.png) | The Download tab showing the abuse.ch/URLhaus rule set still listed as "not installed" after repeated update attempts. |
