# Lab 8 — Site-to-Site VPN (IPsec), Foundation Phase

The final lab was meant to tie the whole semester together: instead of one firewall
protecting one network, split a single OPNsense installation into two independent
"sites" and connect them with an encrypted site-to-site IPsec tunnel — the same approach
a real organization uses to link a branch office back to headquarters over the
untrusted internet. By the time this portfolio was assembled, the entire first phase of
that project was complete — standing up two distinct, correctly-addressed firewall
"sites" from one original VM — but the IPsec tunnel itself had not yet been built or
tested.

## What I did
- Disabled non-essential services (Suricata/IDS) on the original firewall (`OPN_1`) to
  free up resources before cloning it.
- Shut down `OPN_1` in VirtualBox and increased its allocated Base Memory to 4096 MB to
  support running two firewall instances side by side.
- Cloned `OPN_1` as a **Full Clone** named `opn2`, keeping all of its original network
  adapter MAC addresses and its original IP configuration intact, so it would stand in
  for the first, already-existing site.
- On the original `OPN_1` VM, refreshed the MAC address on its network adapters and
  re-addressed its LAN interface to a new subnet, `192.168.11.1/24` — one octet higher
  than the original — so the two firewalls could coexist on the same network without an
  address collision, effectively turning `OPN_1` into the second site.
- Confirmed both firewalls were reachable at their correct, distinct addresses: the
  clone (`opn2`) still answering on the original `192.168.10.1/24` LAN /
  `172.16.10.1/24` DMZ addressing, and the re-addressed `OPN_1` now live and reachable
  over HTTPS at `192.168.11.1`.

## What's left
The actual IPsec tunnel — Phase 1/Phase 2 configuration on both firewalls, the firewall
rules needed to pass traffic over the new IPsec interface, the before/after packet
captures showing traffic moving from plaintext to encrypted ESP, and the three-stage
ping test (firewall-to-firewall, firewall-to-host, host-to-host) used to confirm the
tunnel is actually working — had not been built yet when this portfolio was put
together. Noting that honestly here rather than claiming a tunnel that wasn't actually
tested: everything through the two-site setup above is complete and verified, and the
VPN configuration itself is the next step.

## Evidence
| | |
|---|---|
| ![Full clone](images/img01.png) | Cloning OPN_1 as a Full Clone named "opn2" in VirtualBox, keeping all original network adapter MAC addresses. |
| ![MAC refresh](images/img02.png) | Refreshing the MAC address on one of OPN_1's network adapters after the clone was created. |
| ![Re-addressed console](images/img03.png) | OPN_1's console confirming its LAN interface was successfully re-addressed to 192.168.11.1/24, the new second-site subnet. |
| ![OPN_1 reachable](images/img04.png) | Confirming OPN_1's web GUI is reachable at its new LAN address, https://192.168.11.1. |
| ![OPN_2 original addressing](images/img05.png) | OPN_2 (the clone) console confirming it retained the original site's addressing: LAN 192.168.10.1/24, OPT1/DMZ 172.16.10.1/24. |
