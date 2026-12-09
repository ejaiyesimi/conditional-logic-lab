# 02: FSMO roles, sites and Group Policy

## Goal
Move the FSMO roles between DCs, split the domain into two AD sites on separate networks,
and prove how Group Policy precedence, Block Inheritance and Enforced behave on a real client.

## Design

**Sites**

| Site | Subnet | DC | VLAN |
|---|---|---|---|
| London | 10.10.50.0/24 | LON-DC01 (10.10.50.10) | 50 |
| Coventry | 10.10.60.0/24 | COV-DC01 (10.10.60.11) | 60 |

- Coventry is a real routed network, not just an AD object. pfSense routes between the VLANs
  and only allows AD traffic between them (aliases for the AD TCP and UDP ports).
- One site link, `LON-COV`, with replication every 15 minutes instead of the default 180.
- Each DC uses its partner for DNS first and itself second.

**FSMO**

All five roles end up on COV-DC01. The PDC Emulator is the domain time source, so COV-DC01
syncs from the UK NTP pool and LON-DC01 follows the domain hierarchy.

**Group Policy test**

Three GPOs set the same setting (the sign-in banner title and text) to different values,
so the winner is visible on screen before anyone signs in:

| GPO | Linked to | Banner title |
|---|---|---|
| TEST-Banner-Site | London site | Set by SITE |
| TEST-Banner-Domain | corp.internal | Set by DOMAIN |
| TEST-Banner-OU | CORP/Computers/Workstations | Set by OU |

The client, LON-CL01, is in the London site and the Workstations OU, so all three apply to it.

## Steps

### 1. FSMO roles

Checked where the roles were:
```powershell
netdom query fsmo
Get-ADDomain | Select-Object PDCEmulator, RIDMaster, InfrastructureMaster
Get-ADForest | Select-Object SchemaMaster, DomainNamingMaster
```

Moved the PDC Emulator first, then checked the client could see the change:
```powershell
Move-ADDirectoryServerOperationMasterRole -Identity COV-DC01 -OperationMasterRole PDCEmulator
nltest /dsgetdc:corp.internal /pdc      # from LON-CL01
```

Tried to move the other four as a Domain Admin (`adm-emmanuel`):
```powershell
Move-ADDirectoryServerOperationMasterRole -Identity COV-DC01 `
  -OperationMasterRole RIDMaster, InfrastructureMaster, SchemaMaster, DomainNamingMaster
```
The domain roles (RID, Infrastructure) moved. The forest roles (Schema, Domain Naming) failed
with access denied, because they need Schema Admins and Enterprise Admins. Completed the move
as the forest's built-in Administrator.

Time configuration does not move with the PDC role, so it was set by hand on both DCs:
```powershell
# COV-DC01, new PDC Emulator
w32tm /config /manualpeerlist:"0.uk.pool.ntp.org,0x8 1.uk.pool.ntp.org,0x8" /syncfromflags:manual /reliable:yes /update

# LON-DC01, follows the domain hierarchy
w32tm /config /syncfromflags:domhier /reliable:no /update
Restart-Service w32time
w32tm /resync /rediscover
w32tm /query /source
```

### 2. Sites and subnets

1. In Sites and Services, set up the London and Coventry sites.
2. Created the two subnets and assigned each to its site.
3. Renamed the default site link to `LON-COV` and set replication to 15 minutes.
4. Built VLAN 60 on pfSense, the switch and Proxmox, and added firewall rules allowing only AD ports between the two VLANs.
5. Moved COV-DC01's server object into the Coventry site and re-addressed it to 10.10.60.11 (gateway 10.10.60.1).
   A DC's server object does not follow its IP address, so it has to be moved by hand. Clients and member servers do pick their site from their subnet.
6. Checked replication and DNS between the sites:
   ```
   repadmin /replsummary
   repadmin /showrepl
   ```

### 3. GPO precedence

1. Created and linked the three TEST-Banner GPOs. Each one sets
   *Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options >
   Interactive logon: Message title / Message text for users attempting to log on*.
2. A GPO can't be created directly on a site, only linked. Created TEST-Banner-Site under
   Group Policy Objects, enabled **Show Sites**, then used **Link an Existing GPO** on London.
3. On LON-CL01:
   ```
   gpupdate /force
   gpresult /r /scope computer
   gpresult /h C:\gpreport.html
   ```
4. Restarted and read the banner.

**Result:** the OU GPO won. GPOs are processed Local, Site, Domain, OU, and the last one to
write a setting wins.

### 4. Block Inheritance and Enforced

1. Set **Block Inheritance** on the Workstations OU, then ran `gpupdate /force` and `gpresult /r`.
   Only TEST-Banner-OU applied. Default Domain Policy and TEST-Banner-Domain were listed as
   "Not Applied (Unknown Reason)", which is how gpresult reports a GPO stopped by Block Inheritance.
2. Set **Enforced** on the TEST-Banner-Domain link and refreshed again. TEST-Banner-Domain
   came back, but Default Domain Policy stayed blocked. Enforced only lets through the GPO it is set on.
3. After a restart the banner showed **Set by DOMAIN**. Enforced GPOs are processed last, so
   they beat both Block Inheritance and the OU GPO.
4. Removed Block Inheritance and Enforced afterwards. Left blocked, the OU would not get the
   Default Domain Policy, which includes the password and lockout settings.

## Troubleshooting

**1. Both DCs were syncing time from the internet after the PDC role moved.**
Symptom: `w32tm /query /source` showed a pool.ntp.org server on both LON-DC01 and COV-DC01.
Cause: LON-DC01 had been set to the NTP pool when it held the PDC Emulator role. Moving the
role doesn't change the time configuration, so LON-DC01 kept its manual setting.
Fix: set LON-DC01 back to `/syncfromflags:domhier` and marked COV-DC01 as `/reliable:yes`.
LON-DC01 now reports `cov-dc01.corp.internal` as its source.
Lesson: moving the PDC Emulator is a two-part change. Moving the role and fixing time on
both the old and new holders belong in the same runbook step. Two DCs keeping their own
time works until they drift apart, and then Kerberos fails with errors that look random.

**2. The site GPO never applied.**
Symptom: the gpresult HTML report showed the client in the London site, but
TEST-Banner-Site was in neither the Applied nor the Denied list.
Cause: the GPO had been created under Group Policy Objects but never linked to the site.
The London site's Linked Group Policy Objects tab was empty. A GPO with no link does nothing.
Fix: linked it to London with **Link an Existing GPO**.
Lesson: check the link before suspecting replication. gpresult shows exactly what reached
the client, which is what exposed this. Group Policy Management also edits on the PDC
Emulator by default, which here is in the other site, so in a real outage it is worth
knowing which DC you are writing to.

## Evidence

Sign-in banner with no overrides, from `gpresult /h` on LON-CL01:
```
Policy                                                            Setting    Winning GPO
Interactive logon: Message title for users attempting to log on   Set by OU  TEST-Banner-OU
Interactive logon: Message text for users attempting to log on    OU GPO     TEST-Banner-OU
```

With Block Inheritance on Workstations:
```
    Applied Group Policy Objects
    -----------------------------
        TEST-Banner-OU

    The following GPOs were not applied because they were filtered out
    -------------------------------------------------------------------
        TEST-Banner-Domain
            Filtering:  Not Applied (Unknown Reason)
        Default Domain Policy
            Filtering:  Not Applied (Unknown Reason)
```

With Block Inheritance plus Enforced on the TEST-Banner-Domain link:
```
    Applied Group Policy Objects
    -----------------------------
        TEST-Banner-Domain
        TEST-Banner-OU

    The following GPOs were not applied because they were filtered out
    -------------------------------------------------------------------
        Default Domain Policy
            Filtering:  Not Applied (Unknown Reason)
```
Banner after restart: **Set by DOMAIN**.

Time source after the fix:
```
COV-DC01> w32tm /query /source
0.uk.pool.ntp.org,0x8

LON-DC01> w32tm /query /source
cov-dc01.corp.internal
```

## What I would do in production

- Avoid Block Inheritance. It silently blocks security baselines as well as the GPO you meant to avoid. Use security filtering or WMI filters to target GPOs instead.
- Keep Enforced for a small number of security baselines, and document each one.
- Use site-linked GPOs rarely. They need Enterprise Admin rights to link and are easy to forget because they don't show under the domain. If one is used, record it in the GPO inventory.
- Back up GPOs before changes (`Backup-GPO -All`) and treat changes to linked GPOs as change-controlled.
- Keep Schema Admins empty and add someone only for the length of a schema change.
- Put the time configuration in the runbook for moving or seizing the PDC Emulator, and monitor time skew on DCs.
- Name test GPOs clearly (as here) and delete them when testing ends.

## References
- Microsoft Learn: Transfer or seize FSMO roles in Active Directory Domain Services
- Microsoft Learn: Configure the Windows Time service for the PDC Emulator
- Microsoft Learn: Group Policy processing and precedence
- Microsoft Learn: Active Directory sites, subnets and site links
