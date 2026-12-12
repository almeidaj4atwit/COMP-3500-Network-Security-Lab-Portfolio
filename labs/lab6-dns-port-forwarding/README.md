# Lab 6 — DNS Port Forwarding (Transparent DNS Redirection)

Instead of relying on every client to be configured with the "right" DNS server, this
lab implemented transparent DNS redirection at the firewall: any DNS traffic leaving the
LAN gets silently redirected to OPNsense's own resolver, regardless of what server the
client thinks it's using.

## What I did
- Logged into the OPNsense web GUI and created a **Destination NAT** (port forward) rule
  on the LAN interface that redirects any DNS-destined traffic (port 53) to `127.0.0.1`,
  so it's handled by OPNsense's own Unbound DNS resolver instead of whatever server the
  client originally queried.
- Made sure the rule only triggers for DNS traffic not already headed to the firewall's
  own address, using the Destination/Invert option — otherwise every client's normal DNS
  traffic to the gateway would be needlessly re-routed.
- Verified the auto-generated NAT-redirect firewall rule landed in the correct position
  in the LAN rule list so it wouldn't be shadowed by an earlier rule.
- Tested the redirection by creating a DNS override in Unbound for a public domain
  (`yahoo.com`) pointing to a decoy internal address (`192.168.10.200`), then using
  `traceroute` from the Kali client — first before the override, then after — to confirm
  the overridden address was actually being returned.

## NAT rule (as configured)
```
Interface: LAN
Protocol:  UDP/TCP
Source:    LAN net
Destination: !This Firewall   (Invert match — excludes traffic already aimed at OPNsense)
Dest. port range: 53 (DNS)
Redirect target IP: 127.0.0.1
Redirect target port: 53
```

## Result
The redirection worked exactly as intended: a traceroute to `yahoo.com` before the
override resolved to its real public address and traversed 15+ real hops out to Yahoo's
actual infrastructure, while a second traceroute run after the override came back
resolving `yahoo.com` to the decoy address (`192.168.10.200`) instead and immediately
reported the host as unreachable — clear proof the DNS answer had been substituted. As
an expected side effect, the same override also broke normal browser access to the real
`yahoo.com` (Firefox's "Unable to connect" error) for the rest of the test, which is
correct behavior for a DNS override and was reverted afterward along with the rest of
the lab's test configuration.

## Evidence
| | |
|---|---|
| ![OPNsense booted](images/img01.png) | OPNsense booted and fully operational before beginning the NAT redirection configuration. |
| ![NAT rule](images/img02.png) | The Destination NAT rule redirecting LAN DNS traffic (port 53) to 127.0.0.1, OPNsense's own Unbound resolver. |
| ![DNS override](images/img03.png) | A DNS override created in Unbound mapping yahoo.com to a decoy internal address, 192.168.10.200. |
| ![Traceroute before/after](images/img04.png) | Traceroute to yahoo.com before (real public hops, top) and after (resolving to the decoy 192.168.10.200 and immediately unreachable, bottom) the override took effect. |
| ![Firefox blocked](images/img05.png) | Firefox failing to reach the real yahoo.com — the expected side effect of overriding its DNS record for testing. |
