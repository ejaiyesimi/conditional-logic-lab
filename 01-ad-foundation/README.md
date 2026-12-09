# 01: Build the domain

## Goal
Two domain controllers replicating, an OU structure, and a Windows 11 client joined to the domain.

## Design

| Host | Role | OS | Address |
|---|---|---|---|
| LON-DC01 | First DC, new forest, DNS, all FSMO roles | Server 2025, Desktop Experience | 10.10.50.10 (static) |
| COV-DC01 | Second DC, DNS, Global Catalog | Server 2025, Desktop Experience | 10.10.50.11 (static), later moved to its own site and VLAN |
| LON-CL01 | Client | Windows 11 Enterprise | DHCP from pfSense |

- Forest and domain: `corp.internal`, NetBIOS `CORP`.
- DCs point DNS at their partner first and themselves second, so neither becomes an island after a reboot.
- DNS forwarder on each DC sends non-domain lookups to pfSense.
- PDC Emulator syncs time from the UK NTP pool. Everything else follows the domain hierarchy.
- pfSense DHCP on the lab VLAN hands out the DC as DNS and `corp.internal` as the suffix.

**OU structure:**
```
corp.internal
└── CORP
    ├── Users
    │   ├── Staff
    │   └── Admins
    ├── Computers
    │   └── Workstations
    └── Groups
```
Everything lives under one top-level OU so GPOs can be linked at any level. The default
Users and Computers folders are containers, and GPOs can't be linked to containers.
Daily accounts sit in Staff, admin accounts (`adm-` prefix) in Admins and Domain Admins.
The built-in Administrator is kept for forest-level tasks only.

**UPN suffix:** `conditionallogic.uk` is added to the forest as an alternative UPN suffix, and
test users sign in as `user@conditionallogic.uk`. `corp.internal` can never be verified in Entra,
so this lets users keep the same sign-in name on-prem and in the cloud once sync is set up.
Admin accounts stay on `corp.internal` because they are not synced.

## Steps

**LON-DC01 (GUI, to see every decision):**
1. Checked the evaluation licence (`slmgr /dlv`), activated it, confirmed the server was clean (`Get-WindowsFeature`, not domain joined).
2. Renamed to LON-DC01 before promotion, since the name is baked into DNS and AD.
3. Static IP, DNS temporarily pointing at pfSense.
4. Added the AD DS role, then promoted with **Add a new forest**. Read the generated script under **View script** before installing.
5. After reboot, checked the DNS zones, the `_ldap._tcp.dc._msdcs` SRV record and the forwarder.
6. Set the time source:
   ```powershell
   w32tm /config /manualpeerlist:"0.uk.pool.ntp.org,0x8 1.uk.pool.ntp.org,0x8" /syncfromflags:manual /reliable:yes /update
   Restart-Service w32time
   w32tm /resync /rediscover
   ```

**LON-CL01:**
1. Built on Proxmox with UEFI, TPM 2.0 and VirtIO drivers, VLAN tag 50.
2. Confirmed it could find a DC before joining:
   ```
   nltest /dsgetdc:corp.internal
   ```
3. Joined with `sysdm.cpl`, signed in as a domain user, confirmed `Test-ComputerSecureChannel` returned True.

**COV-DC01 (PowerShell, to prove I understood what the wizard did):**
```powershell
Rename-Computer -NewName COV-DC01 -Restart
# static IP, DNS pointing at LON-DC01
nltest /dsgetdc:corp.internal
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
$cred = Get-Credential CORP\adm-emmanuel
Test-ADDSDomainControllerInstallation -DomainName corp.internal -InstallDns -Credential $cred
Install-ADDSDomainController -DomainName corp.internal -InstallDns -Credential $cred
```
`Install-ADDSForest` creates a forest. `Install-ADDSDomainController` adds to one and needs Domain Admin credentials.

**UPN suffix:**
1. Active Directory Domains and Trusts > right-click the top node (the forest, not the domain) > Properties > UPN Suffixes > added `conditionallogic.uk`.
2. ADUC > test user > Account tab > changed the suffix in the logon name drop-down.
3. Signed in to LON-CL01 with the new name and checked it with `whoami /upn`.

PowerShell equivalent:
```powershell
Get-ADForest | Set-ADForest -UPNSuffixes @{Add="conditionallogic.uk"}
Set-ADUser emmanuel -UserPrincipalName "emmanuel@conditionallogic.uk"
```

## Troubleshooting

**1. Snapshots refused on LON-DC01.**
"The current guest configuration does not support taking new snapshots." One of the VM's
disks was on storage that can't snapshot raw disks. Added a SATA SSD as an LVM-thin pool
(`windows-ssd`) and moved the VM's disks onto it. LVM-thin supports snapshots of raw disks,
and every later Windows VM was created there from the start.

**2. DC reported its time source as "Local CMOS Clock".**
The pool servers ignored the default symmetric NTP mode. Adding the `0x8` client-mode
flag and listing two servers fixed it.

**3. dcdiag failed DFSREvent on the new DC.**
The DFS Replication log showed error 1202 during promotion and a warning just after the
first boot, followed by event 4602 (SYSVOL initialised). DFSR started before AD was
ready. SysVolCheck passed, so this was history, not a live fault. It cleared within 24 hours.

**4. RDP to the client failed with "a user account restriction is preventing you from signing in".**
The local account created during setup had no password, and Windows blocks network
logons for blank-password accounts. Setting a password fixed it. Because neither end was
domain joined yet, that session used NTLM, not Kerberos.

**5. First COV-DC01 promotion failed: duplicate SID.**
```
The domain join cannot be completed because the SID of the domain you attempted
to join was identical to the SID of this machine.
```
The VM was cloned from a template made from LON-DC01's pre-promotion snapshot, without
sysprep. When LON-DC01 created the forest, its machine SID became the domain SID, so the
clone turned up with the same identity as the domain. Never clone a
DC candidate without sysprep `/generalize`.

**6. Second attempt: promoted under the default name, then renamed.**
The server was promoted as `WIN-838H3RVUC0M` and renamed afterwards. Symptoms:
- `repadmin /replsummary` returned operational error 8341
- `dcdiag` Replications: "The target principal name is incorrect"
- System log: `KRB_AP_ERR_MODIFIED` from `cov-dc01$` for `ldap/WIN-838H3RVUC0M`

Kerberos tickets were being requested for the old name's SPNs, but the account
answering was the renamed one, so they couldn't be decrypted. A DC rename touches DNS,
SPNs and replication objects, and a plain `Rename-Computer` doesn't fix all of them.

Fix: treated it as a dead DC. Confirmed all FSMO roles were on LON-DC01
(`netdom query fsmo`), then did a metadata cleanup:
- Deleted the DC object in ADUC with "permanently offline" ticked
- Removed its server object from Sites and Services
- Removed its A, `_msdcs` CNAME and name server records from DNS
- Removed leftover computer objects

Confirmed only LON-DC01 remained and `dcdiag /test:replications` passed, then rebuilt
COV-DC01 from the ISO, renamed **before** promotion.

**7. One partition showed error 1908 after the rebuild.**
`repadmin /showrepl` showed the Schema partition had failed once ("Could not find the
domain controller for this domain") while every other partition succeeded afterwards.
The failure happened during the post-promotion reboot. The schema rarely changes, so
nothing had triggered a retry. Forced it:
```
repadmin /replicate COV-DC01 LON-DC01 "CN=Schema,CN=Configuration,DC=corp,DC=internal"
```
Lesson: read the timestamps in `/showrepl` before fixing anything.

## Evidence

```
PS> Get-ADDomainController -Filter * | Select-Object Name, IPv4Address

Name     IPv4Address
----     -----------
LON-DC01 10.10.50.10
COV-DC01 10.10.50.11
```

```
PS> nltest /dsgetdc:corp.internal    (from LON-CL01)
           DC: \\LON-DC01.corp.internal
      Address: \\10.10.50.10
        Flags: PDC GC DS LDAP KDC TIMESERV GTIMESERV WRITABLE DNS_DC DNS_DOMAIN
               DNS_FOREST CLOSE_SITE FULL_SECRET WS DS_8 DS_9 DS_10 KEYLIST DS_13
```

DC locator SRV records. The domain-wide query returns both DCs, and the site-specific query
returns only the DC in the client's own site:
```
> nslookup -type=SRV _ldap._tcp.dc._msdcs.corp.internal
svr hostname   = lon-dc01.corp.internal   (priority 0, weight 100, port 389)
svr hostname   = cov-dc01.corp.internal   (priority 0, weight 100, port 389)

> nslookup -type=SRV _ldap._tcp.London._sites.dc._msdcs.corp.internal
svr hostname   = lon-dc01.corp.internal   (priority 0, weight 100, port 389)
```
`Server: UnKnown` in nslookup output only means there is no reverse lookup zone for the DNS
server's address. It is not an error.

```
> whoami /upn
emmanuel@conditionallogic.uk
```

Replication was also proven with a real change: a user created on COV-DC01 appeared on
LON-DC01 within seconds, and `repadmin /showobjmeta` showed COV-DC01 as the originating DSA.

## What I would do in production

- Use Server Core for DCs. Less to patch and less to attack.
- Name the forest as a subdomain of a domain the organisation owns.
- Build DCs from a sysprepped template or fresh media, never a clone, and set the final name before promotion.
- Hand clients two DNS servers on different DCs. Here pfSense only hands out one, which becomes a single point of failure.
- Monitor replication (`repadmin /replsummary`) and DC health centrally rather than checking by hand.

## References
- Microsoft Learn: Install a new Active Directory forest using Windows PowerShell
- Microsoft Learn: Clean up AD DS server metadata
