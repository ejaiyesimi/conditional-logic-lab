# 00: Set-up (repo, naming and lab network)

## Goal
Give the lab an isolated network to live on, fix the naming before anything is built,
and set up this repo so every later stage has a home for its write-up.

## Design

The lab runs on a single Proxmox host. pfSense routes between the home network and the
lab VLANs, and every lab network is blocked from the home LAN. pfSense started on a
separate Mac mini and was later moved to a VM on the same Proxmox host. The VLAN and
firewall design didn't change.

| Layer | Setting |
|---|---|
| pfSense | VLAN 50 on the LAN parent interface, named CORP, gateway 10.10.50.1/24 |
| DHCP | CORP pool 10.10.50.100 to .200, kept away from the static range used by DCs |
| Switch (Netgear GS110TP) | VLAN 50 tagged on the Proxmox trunk and the access point port. Home traffic stays untagged on VLAN 1 |
| Proxmox | `vmbr0` made VLAN aware, lab VMs given VLAN tag 50 |
| Wi-Fi | A lab SSID mapped to VLAN 50, for test devices only |

**Firewall rules on CORP** (first match wins, default deny):

| # | Action | Source | Destination | Why |
|---|---|---|---|---|
| 1 | Pass TCP/UDP 53 | CORP subnets | This firewall | Lab can use pfSense for DNS |
| 2 | Block | CORP subnets | PRIVATE_NETS alias (all RFC 1918 ranges) | Keeps the lab off the home network |
| 3 | Pass any | CORP subnets | Any | Internet access |

Rule 1 sits above the block because pfSense's own lab address is itself private.
The home LAN can still reach the lab, because its existing "allow LAN to any" rule lets
it start connections and pfSense is stateful.

**Naming:** the forest is `corp.internal` (see the main README for why). Hosts follow
`SITE-ROLE##`, so the first DC is LON-DC01 and the second is COV-DC01 in a Coventry site.

## Steps

1. Created VLAN 50 in pfSense, assigned it as an interface, gave it a static address.
2. Enabled DHCP on the new interface.
3. Created the `PRIVATE_NETS` alias and the three rules above.
4. Created VLAN 50 on the switch and tagged it on the firewall uplink, Proxmox and AP ports.
5. Ticked **VLAN aware** on `vmbr0` and set tag 50 on the Windows Server VM's NIC.
6. Created this repo with a folder per stage, a write-up template and a `.gitignore` for secrets and VM files.
7. Drew the topology in draw.io and committed both the source and the PNG.

## Troubleshooting

**Wi-Fi clients on the lab SSID got no address.**
The SSID was mapped to VLAN 50, but DHCP never completed and pfSense saw no requests.
Traced the path hop by hop: the client's DHCP broadcast has to cross the AP, the switch
port the AP is on, the uplink, then reach pfSense. The AP's switch port was not tagged
for VLAN 50, so the switch dropped the frames. Tagging it fixed DHCP straight away.
Lesson: a DHCP failure on a new VLAN almost always means a missing tag somewhere on the path.

## Evidence

- Wired VM on VLAN 50 received a `10.10.50.x` address from pfSense, with gateway and DNS `10.10.50.1`.
- Wi-Fi client on the lab SSID received a `10.10.50.x` address after the switch port fix.
- Attempts to reach a home LAN device from the lab were dropped, with hits logged against the
  "Block to private networks" rule.

## What I would do in production

- The firewall now runs as a VM on the same host as the lab, so one host failure takes out
  routing for every site. In production the firewall would be separate hardware, ideally an HA pair.
- Remote access tooling (a VPN subnet router, for example) must respect the same segmentation.
  Anything that routes into the lab VLAN directly bypasses the firewall rules.
- Lab-to-internet would be restricted to what's needed rather than "allow any".
- Switch and firewall changes would go through change control, with the config backed up first.

## References
- pfSense documentation: VLANs and firewall rule processing
