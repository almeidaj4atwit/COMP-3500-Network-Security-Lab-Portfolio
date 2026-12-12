# Lab 0 — Initial Firewall Deployment & Network Foundation

Every later lab depends on this one: before any rule or feature could be tested, the
firewall and the network around it had to exist. This lab built that foundation inside
VirtualBox.

## What I did
- Installed OPNsense as a VM with three virtual network adapters: a Bridged adapter for
  WAN, and two Internal Network adapters for LAN and DMZ, each given a unique MAC address.
- Walked through the OPNsense console installer, assigning `em2` as LAN
  (`192.168.10.1/24`) and `em1` as the OPT1/DMZ interface (`172.16.10.1/24`), leaving WAN
  (`em0`) on DHCP.
- Enabled the DHCP server on the LAN interface so client VMs would pick up an address
  automatically.
- Connected a Kali Linux client to the LAN network, confirmed it received an address in
  the correct subnet, and verified two-way reachability.
- Confirmed the firewall had working internet access by tracerouting out to a public DNS
  server (`8.8.8.8`) from the LAN client, through the firewall's WAN interface.

## Result
By the end of this lab the firewall was fully routable in both directions: LAN clients
could reach the internet through OPNsense's NAT, and the firewall itself was reachable
for administration. This LAN/DMZ/WAN addressing scheme (`192.168.10.0/24`,
`172.16.10.0/24`) stayed the backbone of the network for almost every lab that followed.

## Evidence
| | |
|---|---|
| ![OPNsense console](images/img01.png) | The freshly-installed OPNsense console showing LAN (192.168.10.1/24), OPT1/DMZ (172.16.10.1/24), and a DHCP-assigned WAN address. |
| ![DHCP lease](images/img02.png) | The Kali LAN client receiving a DHCP address (192.168.10.150/24) from the new firewall. |
| ![Traceroute](images/img03.png) | A traceroute from the LAN client out to 8.8.8.8, confirming the firewall is correctly routing and NAT-ing traffic to the internet. |
