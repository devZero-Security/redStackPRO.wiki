<!-- markdownlint-disable MD041 -->

Node kinds declare what they need (compute, a public address, a Windows or Linux
image, outbound routing). Providers declare what they can do. When a topology asks
for something the target cannot deliver, the canvas raises an error at design time
(`CAP001`, `CAP002`, `CAP004`), which is what keeps one provider from forking into
many.

## Support matrix

| Provider | Target ranges | Attack infrastructure |
|----------|---------------|-----------------------|
| GCP      | Tested | Tested |
| AWS      | Tested | Tested |
| Azure    | Tested | Tested |
| Proxmox  | Roadmap | Roadmap |
| ESXi     | Roadmap | Roadmap |

GCP, AWS, and Azure are tested end to end for both target ranges and attack
infrastructure. Proxmox and ESXi are on the roadmap, not yet supported.

## Azure

What has been deployed and validated on Azure:

- **Attack infrastructure:** `minimalc2-cli`, and the full 8-VM `redstack`
  (Mythic, Sliver, and Adaptix teamservers, a collector, a Windows operator,
  and a Kali operator). Both passed `verify.py doors` and `verify.py stack`,
  with a Let's Encrypt certificate on the redirector.
- **Target ranges:** `minilab` (domain controller promotion over WinRM),
  `goad-light`, and `goad-wazuh` (child domain promotion, the parent and child
  trust, MSSQL, and the Wazuh manager and agents).
- **Full GOAD and dracarys:** both deployed clean and validated. Full GOAD: both
  forests and the cross-forest trust, ADCS on ESSOS-CA, and MSSQL. dracarys: the
  KeePass vault and a Linux host joined to the domain.
- **The beacon path:** from an Azure offense range, a Sliver beacon launched as
  patient zero in full GOAD called back through the redirector, and the GOAD
  playbook checks for recon, AS-REP roasting, Kerberoasting, ADCS enumeration, and
  MSSQL impersonation ran through it.

Notes that differ from GCP and AWS:

- **One resource group per range.** `resource_group` in `deploy.tfvars` names
  it (default `{prefix}-{topology name}-rg`), and the default location is
  `eastus2`. The preflight stops the deploy if that group already exists and
  this range's Terraform state does not own it.
- **Sizes and quotas are checked before apply.** Subscriptions differ in which
  VM sizes they may use and how many vCPUs each family gets, so `deploy.sh`
  runs a read-only preflight and stops before anything is created when the
  topology will not fit. See **Azure sizes and quotas** and **The Azure
  preflight** in [[Cloud Prerequisites]].
- **Kali.** The Kali operator starts from a Debian 13 image and the operator
  role converts it to Kali, so there is no Marketplace plan to accept, unlike
  AWS.
- **.NET on Windows Server 2019.** Azure's Windows Server 2019 image ships
  .NET Framework 4.7.2. Where chocolatey needs 4.8 (MSSQL, the KeePass vault),
  the roles install it.
- **Auto-stop** is a Microsoft.DevTestLab per-VM shutdown schedule, which
  needs that resource provider registered. It takes a Windows timezone id, not
  an IANA name: the compiler translates common IANA zones (for example
  `America/New_York` to `Eastern Standard Time`) and refuses one it has no
  mapping for. Use `UTC`, a mapped zone, or a Windows id such as
  `"GMT Standard Time"`.
- **Stop deallocates.** `manage.sh stop` deallocates the VMs, which halts
  compute billing, and the jumpbox keeps its public IP. `manage.sh` `status`,
  `start`, `stop`, and `teardown --force` need the Azure CLI installed and
  logged in; `teardown --force` deletes the whole resource group.
- **No poisoning or relay path.** Like GCP and AWS, Azure's software-defined
  network drops L2 broadcast and multicast, which name-resolution poisoning and
  the relay path need, so `llmnr_poisoning`, `nbtns_poisoning`, `responder`,
  `ntlm_relay`, and `ldap_signing_off` are not planted on any of the three: the
  canvas greys them out and the compiler skips them.
- **Windows client licensing.** Windows 10 and 11 hosts boot Microsoft's client
  images, which Microsoft licenses on Azure only for customers with a
  qualifying license. redStackPRO does not set `license_type`, so eligibility is
  yours to confirm. See **Windows client licensing on Azure** in
  [[Cloud Prerequisites]].

**Name resolution** is the same on Azure as on GCP and AWS: the export creates no
managed private DNS zone on any provider, so do not rely on resolving range hosts
by name from your operator box. Use static hosts entries, which the solution guides
set up.

## Windows workstations

A new workstation (`wks`) defaults to Windows 11: the canvas seeds `windows_11`,
and a workstation with no `os` compiles to it. A domain controller or a plain
server dropped from the palette, or one with no `os`, is Windows Server 2022; the
SQL Server, Web Server, File Server, and AD CS Server presets start as Windows
Server 2019. The shipped blueprints' former Windows 10 workstations are now
Windows 11.

What a Windows 10 or 11 host boots depends on the provider:

| Provider | Windows 11 | Windows 10 |
|---|---|---|
| Azure | the `windows-11` Marketplace image, SKU `win11-26h2-pro` | the `Windows-10` Marketplace image, SKU `win10-22h2-pro-g2` |
| GCP, AWS | Windows Server 2022 | Windows Server 2022 |

GCP and AWS publish no Windows client image, so a Windows 10 or 11 host there
boots Windows Server 2022, and the validator notes it with `CAP005` (info). Windows
10 is past end of support: Microsoft ended it on 2025-10-14. The Inspector lists it
as "Windows 10 (past end of support)", and a host set to `windows_10` on Azure,
Proxmox, or ESXi gets the info note `CAP006`. Neither note blocks an export, and
`windows_10` stays available for labs that need it.

On a client edition of Windows (Azure, and Proxmox or ESXi with a client image),
a user's scheduled tasks start only after someone has signed in at the console
since boot. So a host whose user activity bots run as a user (the logon bot, the
scheduled task, the stored credential, the poisoning bots) signs that user in at
the console at every boot, with the password kept as an LSA secret rather than in
the Winlogon registry key. The host reboots once when this is first set, and
`DEFENSE-BRIEFING.md` lists the sign-in for that host. Server editions, and GCP
and AWS workstations, which boot Windows Server 2022, are unchanged.

## On the roadmap

- **Proxmox** and **ESXi** are on the roadmap and not yet supported. Neither
  can allocate a public address on its own, so redirector reachability there
  depends on a network redStackPRO does not control.

## Quotas, ports and account setup

A deploy stops on a quota far more often than on anything in the topology. The
numbers that bite, per provider, with the exact quota codes and how to raise
them, plus which ingress ports each node kind opens and to whom, are in the
reference manual:
[docs/cloud-prerequisites.md](https://github.com/devZero-Security/redStackPRO/blob/main/docs/cloud-prerequisites.md).

The one to know before you plan a large range is GCP's **`CPUS_ALL_REGIONS`**,
which is counted across every region at once and defaults lower than people
expect. On AWS it is usually **Elastic IPs**, which default to 5.
## Exposure

Exposure is a ceiling, not a default. A segment declares how exposed its hosts may be,
and the compiler will not emit a host more exposed than its segment allows. If a host
asks for a public address in a segment that permits none, the validator raises `EXP005`
rather than deploying something that reads as exposed and is actually unreachable.
See [[Validation]].
