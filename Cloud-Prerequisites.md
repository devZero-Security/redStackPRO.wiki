<!-- markdownlint-disable MD041 -->

Two things have to be true before you run `deploy.sh`, and redStackPRO cannot
do either for you (see [[Concepts]], the export is the boundary):

1. **Your cloud identity can create the resources the export builds.** VPCs
   or networks, subnets, security groups or firewall rules, instances, and
   elastic or static IPs, at minimum.
2. **Your machine has the tools the deploy script needs.** Terraform 1.5 or
   newer, ssh, tar, Python 3.8 or newer, and your cloud's CLI (`gcloud`, `aws`,
   or `az`), none of which redStackPRO installs.

This page covers GCP, AWS, and Azure, the three providers tested end to end.
Proxmox and ESXi are on the roadmap, not yet supported; see [[Providers]] for
their status. Every provider's quotas now sit together in the reference manual,
linked below.


## What your machine needs

| | |
|---|---|
| Always | `terraform` 1.5 or newer, `ssh`, `tar`, and Python 3.8 or newer |
| GCP | The Google Cloud CLI (`gcloud`): for the login, which `deploy.sh` checks with it, and for `manage.sh` `status`, `start`, `stop`, and `teardown --force` |
| AWS | The AWS CLI (`aws`): for `aws configure`, which `deploy.sh` checks with `aws sts get-caller-identity`, and for `manage.sh` `status`, `start`, `stop`, and `teardown --force` |
| Azure | The Azure CLI (`az`): for `az login`, and for `manage.sh` `status`, `start`, `stop`, and `teardown --force`. A deploy with a service principal runs without it |
| Never (installs itself) | Ansible: the deploy installs it on the jumpbox over ssh, nothing to add on your machine |

Of these, `ssh` and `tar` ship with Git for Windows and come stock on
macOS and Linux; you install Terraform, a real Python 3.8+, and the cloud CLI
yourself (see [[Getting Started]]). Once these are present the deploy runs the
same way on all three. On Windows, run `.\deploy.ps1` rather
than `bash deploy.sh` at a PowerShell prompt: PowerShell's `bash` resolves to
the WSL launcher, a different filesystem with a different home directory and
different cloud credentials. `deploy.ps1` finds Git Bash
(`C:\Program Files\Git\bin\bash.exe` or your user-scope install) and calls it
directly. If Git for Windows is not installed, `deploy.ps1` says so and
points at <https://git-scm.com/download/win>.

The deploy also looks for a working Python at `python3`, `python`, or `py`,
in that order, and runs a quick check rather than trusting `PATH`: on
Windows, the Microsoft Store's `python3` stub is on `PATH` by default and
merely prints an advert, so a plain `command -v` check would pass and then
fail on the first real use. Install a real Python 3.8+ if none of the three
runs.


## Can your cloud identity build this?

It needs to create networks or VPCs, subnets, firewall rules or security groups,
instances, and static or elastic IPs. An account that administers its own
subscription, project or AWS account already can.

The deploy checks this for you before it creates anything, on every provider,
so a shortfall is a message rather than a half-built range. If your identity is
scoped tighter, or a deploy stops on a permission or a quota, the exact
permission lists, the quota codes that bite, the Azure resource providers that
must be registered, the sizes each provider offers and what each preflight
checks are all in the reference manual:
[docs/cloud-prerequisites.md](https://github.com/devZero-Security/redStackPRO/blob/main/docs/cloud-prerequisites.md).

One worth knowing before you plan a big range: on GCP the cap that usually stops
a deploy is **`CPUS_ALL_REGIONS`**, which defaults to far less than people expect
and is counted across every region at once, so another region does not escape it.
The GCP preflight checks it by name.

## Authenticate: AWS CLI

If you do not already have the AWS CLI, install it from the official
per-OS instructions:
<https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html>

On Windows, `winget` installs it (PowerShell):

    winget install -e --id Amazon.AWSCLI

The install only updates PATH for new windows, so open a new PowerShell window
in the export folder before you log in.

Then configure it:

    aws configure

This prompts for an access key ID, a secret access key, a default region,
and a default output format, and writes them to `~/.aws/credentials` and
`~/.aws/config` (`C:\Users\<you>\.aws\` on Windows). Confirm it worked:

    aws sts get-caller-identity

That should print your account id and the IAM identity you just configured.
Terraform reads the same standard AWS credential chain the CLI does
(environment variables, then `~/.aws/credentials`), so nothing further is
needed for `terraform apply` to pick up what `aws configure` just wrote. See
the full precedence order:
<https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html>

## Authenticate: gcloud CLI

If you do not already have it, install the gcloud CLI from the official
per-OS instructions: <https://cloud.google.com/sdk/docs/install>

On Windows, `winget` installs it (PowerShell):

    winget install -e --id Google.CloudSDK

The install only updates PATH for new windows, so open a new PowerShell window
in the export folder before you log in.

Then run both of these:

    gcloud auth login
    gcloud auth application-default login

Both matter, and only the first is obvious when it lapses. `gcloud auth
login` signs in the CLI itself; `gcloud auth application-default login`
writes Application Default Credentials (ADC), a separate credential file
that Terraform's Google provider (and the generated `deploy.sh`) actually
reads. `deploy.sh` checks for ADC before it applies anything. If it is
missing, it stops with `GCP credentials are not set.` and prints both login
commands, each on its own line, rather than a raw Terraform authentication error.
See the ADC docs:
<https://cloud.google.com/docs/authentication/provide-credentials-adc>

Point the CLI at the right project:

    gcloud config set project <project-id>

If you do not have a project yet, or need to enable billing on one, see
[[Providers]] for the `gcloud projects create` / `gcloud billing projects
link` commands.

## Authenticate: Azure CLI or a service principal

`deploy.sh` accepts either an `az login` session or a service principal in
the environment. Use `az login` on your own machine; use a service principal
for a shared or headless identity.

If you do not already have it, install the Azure CLI from the official
per-OS instructions:
<https://learn.microsoft.com/cli/azure/install-azure-cli>

On Windows, `winget` installs it (PowerShell):

    winget install -e --id Microsoft.AzureCLI

The install only updates PATH for new windows, so open a new PowerShell window
in the export folder before you log in.

**With `az login`:**

    az login
    az account set --subscription <subscription-id>
    az account show --query id -o tsv

The last command prints the subscription id. Put it in `deploy.tfvars` as
`subscription_id`. Terraform's azurerm provider reads the `az login` session
directly, so nothing further is needed for apply.

**With a service principal:** create one with `Contributor` on the
subscription:

    az ad sp create-for-rbac --name redstackpro --role Contributor --scopes /subscriptions/<subscription-id>

It prints an `appId`, a `password`, and a `tenant`. Export them, with the
subscription id, before you run `deploy.sh` (bash or Git Bash):

    export ARM_CLIENT_ID=<appId>
    export ARM_CLIENT_SECRET=<password>
    export ARM_TENANT_ID=<tenant>
    export ARM_SUBSCRIPTION_ID=<subscription-id>

PowerShell, before `.\deploy.ps1`:

    $env:ARM_CLIENT_ID="<appId>"
    $env:ARM_CLIENT_SECRET="<password>"
    $env:ARM_TENANT_ID="<tenant>"
    $env:ARM_SUBSCRIPTION_ID="<subscription-id>"

When these are set, azurerm uses the service principal ahead of any
`az login`, and so does the preflight. Set `subscription_id` in
`deploy.tfvars` as well. Treat the secret like any credential: it never goes
in the export, and `deploy.tfvars` has no field for it.

**`manage.sh` needs `az` either way.** `status`, `start`, and `stop` run
through the Azure CLI (`az vm list`, `az vm start`, `az vm deallocate`), so
the CLI has to be installed and logged in (`az login`, or
`az login --service-principal` with the same credentials). `teardown --force`
deletes the whole resource group with `az group delete`; without `az` it says
so and falls back to a plain `terraform destroy`. A plain `teardown` is
`terraform destroy` and needs no `az`. See **Managing a range** in
[[Deploying a Range]].


## Proxmox, ESXi

GCP, AWS, and Azure are tested end to end, and the permission guidance above
covers those three. Proxmox and ESXi are on the roadmap, not yet supported,
and cannot allocate a public address on their own. See [[Providers]] for
current status before planning a deploy on either.
