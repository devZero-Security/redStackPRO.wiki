<!-- markdownlint-disable MD041 -->

A deployed range is yours to run: see what is up, stop it between sessions, add or
remove an operator, and tear it down when the work is done. Everything on this page
runs from the export folder, the one holding `deploy.sh`, after a deploy has
finished. Standing one up is [[Deploying a Range]].

> [!CAUTION]
> A stopped range still bills. Disks and reserved public addresses keep costing
> money while the instances are off, and on AWS and Azure so does the NAT gateway.
> Teardown is the only thing that stops the meter.

## The lifecycle script

Every jumpbox export ships a lifecycle script, `manage.sh` (and `manage.ps1` for
Windows PowerShell), with four subcommands. Run them from the export root, the
folder holding `deploy.sh`.

Ranges are meant to be stood up, used, and torn down, so nothing keeps costing
money after the work is done. Teardown runs the destroy for you: it copies
`deploy.tfvars` into `terraform/` and then destroys.

macOS, Linux, or Git Bash:

    bash manage.sh status
    bash manage.sh stop
    bash manage.sh start
    bash manage.sh teardown

Windows PowerShell:

    .\manage.ps1 status
    .\manage.ps1 stop
    .\manage.ps1 start
    .\manage.ps1 teardown

Run it with no command (or `help`, `-h`, `--help`) for a help screen written for
this export: the range name, provider, and region, the resource group (Azure) or
GCP project read from `deploy.tfvars`, or on AWS the CLI profile from `AWS_PROFILE`
(`default` when unset), each command and what it does on this
provider (what still bills after `stop`, what `teardown --force` deletes first),
the auto-stop schedule, and the CLI and login it needs. An unknown command or
option prints the same screen and exits 1.

macOS, Linux, or Git Bash:

    bash manage.sh

Windows PowerShell:

    .\manage.ps1

![The manage.ps1 help screen for a GOAD-Light range: a MANAGE GOAD-Light box with the provider, region, resource group, and auto-stop schedule, then the status, stop, start, and teardown commands with what each does on Azure, and two examples.](images/terminal-manage-help.png)

`status`, `start`, and `stop` run through your cloud's CLI (`gcloud`, `aws`, or
`az`), which has to be installed and logged in; each checks for it first, and exits
nonzero when the call fails on any instance. Each opens on a title box like the
top of the help screen, without the wordmark: the command (`STATUS`, `START`, or
`STOP`), the range name, the provider and region, and the resource group, project,
or profile. They act on this range's own instances only, never the whole account
or project, and on AWS they use the region from `deploy.tfvars`.

- `status`: one table for the range, each instance's state and public address,
  with the portal address in the box above it.
- `stop` and `start`: the cost lever between runs. `stop` halts the instances so
  they stop billing for compute (GCP, AWS, and Azure all support this live), and
  `start` brings them back without a redeploy; provisioning is not re-run. Disks
  and reserved public addresses still bill while stopped, and on AWS and Azure so
  does the NAT gateway; the help screen lists them for this export. On Azure, `stop`
  deallocates the VMs, which is what halts compute billing there, and the jumpbox
  keeps its public IP.
- `teardown`: deletes the whole range with `terraform destroy`. It cannot be
  undone, so it asks first (see below).
- `teardown --force`: recovery for an interrupted deploy (see below).

![manage.ps1 status for a GOAD-Light range on Azure: a STATUS GOAD-Light box with the provider, resource group, and portal URL, then a table of the four VMs (def-castelblack, def-jumpbox, def-kingslanding, def-winterfell), each VM running, with the jumpbox's public address.](images/terminal-manage-status.png)

Proxmox and ESXi exports, which are on the roadmap, offer `teardown` only.

### Teardown

`teardown` first shows a `TEARDOWN` box with what it is about to delete (the range,
provider, region, and resource group, project, or profile) and a red line saying it
deletes the whole range and cannot be undone, then asks you to type the range name,
or `yes`. Any other answer deletes nothing. `--yes` skips the question, in either
order with `--force`. `manage.ps1` asks with Read-Host. `manage.sh` asks only on a
terminal: without one and without `--yes` it stops and deletes nothing, so a script
cannot hang on the question.

The destroy then prints as one step, `terraform destroy`, shaped like a deploy
phase without a number: the plan line, one red `-` line per deleted resource, and
`ok` with the count destroyed and how long it took, then a green `DONE` box
(`The range is deleted.`) naming the teardown log, or a red `FAILED` box.
Everything Terraform printed goes to `logs/teardown-<UTC-timestamp>.log`, and that
log ends on a `result: ok` or `result: FAILED (exit N)` line.

![manage.ps1 teardown --yes on a GOAD-Light range: terraform destroy with a plan of 0 to add, 0 to change, 41 to destroy, the def- resources deleted each with its time, ok 41 destroyed in 3m45s, and a green DONE box reading The range is deleted.](images/terminal-teardown.png)

macOS, Linux, or Git Bash, without the question:

    bash manage.sh teardown --yes

Windows PowerShell, without the question:

    .\manage.ps1 teardown --yes

`teardown --force` is recovery for an interrupted deploy. If you stop `deploy.sh`
partway (Ctrl-C, a closed terminal), the cloud can hold instances Terraform created
but never recorded in its state. A plain `teardown` cannot see those and may fail
trying to destroy a network they still sit in; its `FAILED` box then gives the
`--force` command. `--force` clears the cloud side first, then runs the destroy:

- GCP and AWS: it deletes (GCP) or terminates (AWS) this range's instances only.
  Every instance carries a `redstackpro_deploy` label (GCP) or tag (AWS), a random
  id Terraform keeps in this deployment's state. The sweep takes the instances in
  that state plus any carrying its id, which still finds one an interrupted apply
  created but never recorded. Other ranges in the same project or region are not
  touched, and with no state it deletes no instance. It needs `gcloud` or `aws`.
  The sweep covers instances only, so after a forced teardown on GCP or AWS check
  the console for a leftover static or Elastic IP or NAT gateway.
- Azure: it deletes the range's whole resource group with `az group delete`, then
  runs the destroy. Without `az` it says so and runs the plain destroy.

macOS, Linux, or Git Bash:

    bash manage.sh teardown --force

Windows PowerShell:

    .\manage.ps1 teardown --force

After a clean teardown, re-running `deploy.sh` starts fresh.

If you deployed redStack (attack infrastructure) and a range as separate exports,
each has its own `terraform/` state in its own folder and needs its own teardown:
run `manage.sh teardown` (or `.\manage.ps1 teardown`) once per export.

## Managing several ranges

Each export is independent. Its Terraform state is local to that export's own
`terraform/` folder, and there is no central fleet view across exports: the canvas
tracks nothing after Download, and one export knows nothing about another. The
recommended pattern is one folder per range, each with its own `deploy.tfvars` and
its own state, and you run `manage.sh status` (or `.\manage.ps1 status`) per range
from inside its folder. Teardown is likewise per folder.

Give each range a distinct **prefix** (the field next to the topology name on the
canvas) so its host names stay clear across your folders. On GCP two ranges in one
project need it: every resource name is built from the prefix and a node id (the
auto-stop policy is `<prefix>-auto-stop`), with no per-deployment suffix, and
network and firewall rule names are unique across the whole project, so a second
range with the same prefix stops at apply on a name already in use, in any region.
The shipped blueprints all start on `def` (defense) or `off` (offense), so change
the prefix before the second deploy. On AWS the names that must be unique in the
account or region (the key pair and the auto-stop IAM role and schedule) carry an
automatic per-deployment suffix, so ranges in one account never collide. On Azure
the resource group is the range. Its default name comes from the prefix and the
topology name, so two ranges with different names get different groups, and the
preflight stops an export whose group already exists outside its own state.

## Operators after deploy

An attack-infrastructure jumpbox names its team in the `operators` field, set on the
canvas before you compile (see **Operator access** in [[Deploying a Range]]). With a
`wireguard` or `openvpn` access mode you can also add or remove a teammate on a
running jumpbox, without a redeploy:

    sudo rsp-operator add <handle> [role]
    sudo rsp-operator remove <handle>
    sudo rsp-operator list

`rsp-operator` generates or revokes the VPN credential and the portal account
(an operator added this way gets a portal password of their own, which it
prints), and keeps a durable roster at `/opt/redstackpro/vpn/operators.json`, so
an operator added this way survives the next redeploy. A `public` jumpbox has no
`rsp-operator`: change `operators` on the canvas and deploy again.

A defensive range ignores all of this: `operators`, `access_mode`, and the rest
are attack-infrastructure-only fields, and a defense range keeps the plain
public portal.

## Attaching your own machine to the range network

A VPN access mode is not only for teammates. A handle in `operators` can stand
for a machine rather than a person, which is how you put a box of your own onto
the range network: a build machine, a laptop, or anything carrying tooling you
would rather not install on the Kali operator. Windows, Linux and macOS all work
the same way here, since this is a WireGuard or OpenVPN client and nothing more.

The portal is not the mechanism. Guacamole is the browser path *into* range
hosts; it does not reach back out to a machine of yours.

Give the machine its own handle and deploy with `access_mode` set to `wireguard`
or `openvpn`, or add it to a jumpbox that is already running:

    sudo rsp-operator add buildbox

Then fetch that handle's client config and import it on the machine:

    scp -i keys/id_ed25519 redop@<jumpbox-ip>:/opt/redstackpro/vpn/buildbox.conf .

Once the tunnel is up, the machine sits on the range network: it reaches range
hosts at their private addresses, and range hosts reach it. That is what makes it
usable as a build or staging box rather than one more portal login.

Give each machine a handle of its own rather than sharing one with a person. The
credential is per handle, so a shared one cannot be revoked for the machine
without cutting off the operator too.

