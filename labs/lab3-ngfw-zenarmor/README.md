# Lab 3 — Next-Generation Firewall (Zenarmor / Sensei)

A traditional stateful firewall only reasons about IPs, ports, and protocols. This lab
extended OPNsense with **Zenarmor** (the current name for the Sensei plugin), a
next-generation firewall module that adds deep packet inspection: application
awareness, web categorization, and reporting on what's actually moving across the
network instead of just where it's allowed to go.

## What I did
- Freed up resources on the OPNsense VM (increased RAM, confirmed CPU execution cap) and
  installed the required plugins (`os-sunnyvalley`, `os-sensei`), bringing Zenarmor
  online with its own reporting database (MongoDB).
- Configured Zenarmor's **App Control** policy to actively block specific applications:
  blocked the Tor Browser's ability to reach the Tor network, and separately blocked the
  Discord application and website as an example of filtering traffic that doesn't belong
  on an enterprise network.
- Used Zenarmor's **Web Control** and exclusions list to filter specific websites by
  domain — first `zoosk.com`, then a second (alcohol-related) site — both proven with a
  true before/after test rather than just screenshotting the configuration.
- Used the **Reports** tab to produce administrative evidence of policy enforcement:
  filtered views showing inbound vs. outbound traffic, a "Top Remote Hosts" breakdown,
  and a report showing both a successful and a blocked connection attempt to the same
  site.

## Result
Every control was verified with a real before/after pair rather than just a settings
screenshot: Tor successfully attempting to connect, then failing once blocked;
Discord's website loading normally, then returning a connection error once filtered;
`zoosk.com` loading, then failing to resolve once added to the blacklist. That
before/after discipline carried through to the rest of the semester's deliverables.

## Evidence
| | |
|---|---|
| ![Topology](images/img01.png) | The network topology used throughout the NGFW lab: a LAN of clients behind OPNsense, with a DMZ hosting DNS/web/mail/proxy services. |
| ![Tor blocked](images/img02.png) | Tor Browser blocked in Zenarmor's App Control policy. |
| ![Tor fails](images/img03.png) | With the App Control rule active, Tor Browser fails to establish a connection to the Tor network. |
| ![Discord blocked](images/img04.png) | Discord's website failing to load ("Secure Connection Failed") after App Control blocked it. |
| ![zoosk before](images/img05.png) | zoosk.com loading normally, before the Web Control filter was applied. |
| ![zoosk after](images/img06.png) | zoosk.com blocked after the domain was added to Zenarmor's exclusions/blacklist. |
| ![Report before](images/img07.png) | A successful connection to an alcohol-related site, captured before filtering, for the before/after report deliverable. |
| ![Report after](images/img08.png) | The same site failing to load after the Web Control rule was applied — proof the filter is functioning. |
