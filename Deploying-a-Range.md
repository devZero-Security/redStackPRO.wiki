# Deploying a Range

You deploy the export from your own machine, under your own credentials. redStackPRO
is not in the loop once you press Download.

## Check AWS quotas first (per region)

On AWS, scope your quotas for the target region before the first apply. A compile does
not check them, and a shortfall surfaces mid-apply, after instances are up, leaving
partial infrastructure to destroy. Each item is per region, so a new region means
re-checking.

- Elastic IPs: the default is 5 per region. A defense/AD range uses about 2, an
  offense range about 3, so the default holds only one or two concurrent ranges.
  Request an increase in advance.
- vCPUs: a large AD range (for example full GOAD plus a SIEM) can exceed the default
  running On-Demand vCPU limit. Raise it before large deploys.
- Kali: a Kali operator needs a one-time Marketplace subscription on the account, per
  region. redStackPRO touches no account, so you subscribe once per region.
- Key pair name: it is region-global and defaults to `<prefix>-key`, so keep the
  topology prefix unique per range to avoid a collision.

See [[Providers]] for the quota table and the increase commands.

## Make an SSH key

The deploy authenticates to the hosts with an SSH key, and the public half is written
into each host at creation, so make the key before the first apply.

macOS, Linux, or Git Bash on Windows:

    ssh-keygen -t ed25519 -f keys/id_ed25519 -N ""

Windows PowerShell (the quoting differs):

    ssh-keygen -t ed25519 -f keys\id_ed25519 -N ''

`keys/` sits beside the export's README. Already have a key? Point at it with
`REDSTACKPRO_SSH_KEY=/path/to/key`.

## Fill in the variables

Open `export/terraform/terraform.tfvars` and set:

- `ssh_public_key`: the single line from `keys/id_ed25519.pub`.
- `operator_source_ranges`: the addresses you connect from, each as a `/32`. Narrow it
  from the default `0.0.0.0/0`.
- `region` (AWS) or `project` and `region` (GCP), plus any topology-specific inputs the
  briefing names.

Authenticate to your cloud first: `aws configure` then `aws sts get-caller-identity`,
or `gcloud auth application-default login`.

## Run the deploy

Windows PowerShell, from the export folder:

    .\deploy.ps1

macOS, Linux, or Git Bash:

    bash deploy.sh

On Windows do not run `bash deploy.sh` at a PowerShell prompt: that `bash` is the WSL
launcher, a different filesystem with different credentials. `deploy.ps1` finds Git Bash
and calls it correctly.

`deploy.sh` applies the Terraform, then provisions from the range's own jumpbox. The
managed hosts sit on a private subnet nothing else can reach, so provisioning runs from
inside the range rather than from your laptop. Your cloud credentials stay on your
machine throughout.

`RANGE-BRIEFING.md` in the export lists the credentials and what is planted where.

## Redirectors need a real domain

A redirector is the one host that answers to the internet by name. A domain has to be
registered and pointed at the box by a human, and nothing can invent one. Any shipped
example that carries a redirector arrives one field short on purpose, and the
validator says so with `RDR001`.

Supply a domain you control, either in the canvas inspector before you compile, or on
the command line:

    redstackpro compile <template> --hostname your-domain.example -o export

After apply, create the A record the briefing names, pointing your subdomain at the
redirector's address. See [[Redirectors and Cover Stories]].

## Teardown

Teardown is a command in the export, not a button in the canvas. The briefing names
it. Ranges are meant to be stood up, used, and torn down, so nothing keeps costing
money after the work is done.

## Providers

GCP and AWS are deployment-proven. See [[Providers]] for the full matrix and the
notes on the preview providers.
