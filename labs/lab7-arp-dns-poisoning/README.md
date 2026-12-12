# Lab 7 — ARP Cache Poisoning & DNS Spoofing (Offensive Lab)

Every earlier lab was about building and tuning defenses. This one flipped the
perspective: using **Ettercap** to actually carry out the man-in-the-middle attacks
those defenses exist to stop, on an isolated NAT Network segment separated from the
OPNsense environment.

## What I did
- Set up two Kali/Linux VMs attached to an isolated VirtualBox NAT Network (disconnected
  from OPNsense for this exercise) and confirmed they could reach each other.
- Launched Ettercap (`sudo ettercap -G`), selected the two targets (a victim host as
  Target 1, the default gateway as Target 2), and enabled **ARP poisoning** with remote
  sniffing, putting the network interface into promiscuous mode to intercept traffic
  between them.
- With poisoning active, had the "victim" machine log into a deliberately vulnerable
  test site (`testphp.vulnweb.com`) and separately `demo.testfire.net`, and captured the
  plaintext HTTP username and password directly off the wire in Ettercap's sniffing
  output — proving how trivially credentials leak over unencrypted HTTP once a
  man-in-the-middle foothold exists.
- Moved on to DNS spoofing: edited Ettercap's `etter.dns` host file to add forged
  A/PTR records redirecting `facebook.com` (and its subdomains) to an unrelated IP
  address (see [`notes/etter-dns-entries.txt`](notes/etter-dns-entries.txt) for the
  general entry format used).
- Re-ran ARP poisoning and activated Ettercap's `dns_spoof` plugin, confirming in the
  Ettercap log that DNS responses for `facebook.com` and its subdomains were being
  rewritten in real time to the spoofed address, then confirmed the redirection from the
  victim's browser.

## Result
Both attacks worked as intended: the ARP poisoning step cleanly exposed plaintext login
credentials from a victim session, and the DNS spoofing step successfully hijacked
resolution for a real domain, sending the victim to an address of my choosing instead of
the actual site. Carrying these out firsthand made the earlier defensive labs click into
place — segmentation and encrypted tunnels aren't abstract best practices, they're the
specific countermeasures that make this exact class of attack far harder to pull off.

## Evidence
| | |
|---|---|
| ![Targets + creds](images/img01.png) | Ettercap's target list (victim at 192.168.10.14, gateway at 192.168.10.1) alongside plaintext HTTP credentials captured off the poisoned connection. |
| ![Second creds](images/img02.png) | A second set of plaintext credentials captured from a login to another test site (demo.testfire.net). |
| ![etter.dns edit](images/img03.png) | Editing Ettercap's etter.dns file to insert forged DNS records redirecting facebook.com and www.facebook.com to an attacker-chosen address. |
| ![dns_spoof active](images/img04.png) | Ettercap's dns_spoof plugin actively rewriting DNS responses for facebook.com and its subdomains in real time. |
| ![Redirect proof](images/img05.png) | The victim's browser landing on an unrelated page instead of facebook.com — proof the DNS spoof successfully redirected the connection. |

> **Scope note:** carried out entirely inside an isolated VirtualBox NAT Network against
> my own VMs and public test/training targets (`testphp.vulnweb.com`,
> `demo.testfire.net`) — never against production systems or real third-party traffic.
