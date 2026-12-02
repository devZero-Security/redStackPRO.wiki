<!-- markdownlint-disable MD041 -->

## Before you begin

These are separate from redStackPRO itself; redStackPRO only generates the files
that need them.

- [ ] **Terraform** 1.5 or newer installed, to apply the export.
- [ ] **Python 3.8 or newer, `ssh`, and `tar`** on the machine you deploy from.
      macOS and Linux ship `ssh` and `tar`; on Windows, Git for Windows supplies
      them and Git Bash. Install a real Python, not the Microsoft Store stub.
- [ ] **The AWS CLI**, **the gcloud CLI**, or **the Azure CLI** installed, for
      whichever cloud you target. On Windows, `winget` installs each; the Export
      panel gives the command.
- [ ] **A cloud account with credentials and billing set up**, GCP, AWS, or Azure
      (see [[Providers]] for GCP's project and API setup, and Azure's subscription
      and resource providers). You will authenticate to it when you deploy; see
      [[Deploying a Range]].

For the permissions your cloud identity needs, the exact local tools, and AWS CLI,
gcloud, and Azure CLI auth quick-starts, see [[Cloud Prerequisites]].

The canvas itself only needs Docker, or Python and Node, below.

## Run with Docker

The whole canvas in one container, the API and the web app on one port:

    docker compose up                    # runs the pinned 0.11.1 image, http://127.0.0.1:8000
    docker compose up --build            # build the image from this checkout instead

Or pull the published image:

    docker run -p 8000:8000 -v redstackpro-data:/data ghcr.io/devzero-security/redstackpro:latest

The canvas listens on 8000 inside the container. To serve it on a different host
port, change the left half of the mapping (`-p 8787:8000`), or set
`REDSTACKPRO_PORT` for compose:

    REDSTACKPRO_PORT=8787 docker compose up           # bash / Git Bash

    $env:REDSTACKPRO_PORT=8787; docker compose up     # PowerShell

The image is the composition layer only. It carries no Terraform, Ansible, or cloud
SDK, and never holds your credentials. You run the export it produces yourself.

For a shared deployment, Compose has an optional Postgres backend:

    REDSTACKPRO_DATABASE_URL=postgresql+psycopg://redstackpro:redstackpro@db:5432/redstackpro \
      docker compose --profile postgres up

PowerShell:

    $env:REDSTACKPRO_DATABASE_URL="postgresql+psycopg://redstackpro:redstackpro@db:5432/redstackpro"
    docker compose --profile postgres up

## Run from source

Python 3.11 or newer, and Node 24 for the canvas.

    git clone https://github.com/devZero-Security/redStackPRO.git
    cd redStackPRO
    python -m venv .venv
    . .venv/bin/activate            # bash (Linux / macOS)
    .venv\Scripts\Activate.ps1      # PowerShell (Windows)
    pip install -e ".[dev]"

The canvas is two processes, the API and the web app. Start the API:

    redstackpro serve                    # the API, http://127.0.0.1:8000

It keeps that terminal busy. In a second terminal, from the repo root:

    cd frontend
    npm install
    npm run dev                          # the canvas, http://localhost:5173

Open the canvas at <http://localhost:5173>. Port 8000 serves the canvas only after a
`npm run build` in `frontend/`.

`redstackpro serve --port 8787` moves the API to a different port. Point the canvas
dev server at it:

    REDSTACKPRO_API=http://127.0.0.1:8787 npm run dev                # bash / Git Bash, in frontend/

    $env:REDSTACKPRO_API = 'http://127.0.0.1:8787'; npm run dev      # PowerShell, in frontend/

## Your first topology

Five minutes from an empty canvas to a zip you can deploy.

**1. Pick a mode.** **Defense** builds Active Directory ranges, **Offense** builds
attack infrastructure. The switch is top left, beside the wordmark, and it only
changes which parts the palette offers you.

![The canvas toolbar in two rows. The top row has the redStackPRO wordmark with v0.10.0 beneath it, the Offense and Defense mode switch with Offense selected, an Unsaved topology dropdown, the Library, New and Duplicate buttons, the topology name field reading Untitled, a prefix field set to off, the cloud provider selector showing GCP, then 0 errors, 0 warnings, 0 info, Not saved and Save. The second row has Undo, Redo, Load blueprint and Tidy.](images/canvas-toolbar.png)

**2. Choose your cloud** in the provider selector on the right of that toolbar.
GCP, AWS or Azure. You can change it later; the topology is not tied to one.

**3. Load a blueprint.** Either press **Load blueprint** in the toolbar, or pick one from the top of the palette on the left. In Defense the
GOAD group holds eight labs; **GOAD-Light** is the usual starting point, at three
machines. In Offense, start with **redStack**.

![The Blueprints section of the palette in Defense mode, showing the GOAD group expanded with eight labs: GOAD, GOAD-Light, GOAD-Mini, NHA, SCCM, DRACARYS, MINILAB and GOAD-Wazuh, each with a one-line description.](images/canvas-blueprints-defense.png)

The topology appears on the canvas. GOAD-Light is two domains in one forest, with
the trust drawn between them, three Windows machines and a jumpbox.

![GOAD-Light on the canvas: a net01 network containing a sub01 subnet, which holds the sevenkingdoms domain with kingslanding, and the north domain with winterfell and castelblack, with trust arrows between the two domains, and a jumpbox below them that manages one network.](images/canvas-goad-light.png)

A shipped blueprint opens read-only, so you cannot damage the baseline. Edit it and
the canvas makes it your own copy. See [[Library and Blueprints]] for what loading,
saving and publishing each do.

**4. Open the Export tab**, top right. The canvas validates and compiles as you
work, so the panel already knows how many files the export is and which provider
it targets. Set **Deploy from** to the machine you will run the deploy on, since
Windows and macOS or Linux get different scripts.

![The Export panel for GOAD-Light: a WORKING DIRECTORY header reading 209 files, 966 kB, gcp, a Deploy from dropdown set to Windows, and a Download button. Below them, three numbered steps: extract it and make a key with ssh-keygen, put keys/id_ed25519.pub into deploy.tfvars as ssh_public_key, and authenticate to gcp then run deploy.ps1 in PowerShell.](images/canvas-export-panel.png)

**5. Press Download.** You get a zip holding a complete working directory.

**6. Follow the steps the panel lists.** It gives you the exact commands for the
provider and the system you chose, in order. [[Deploying a Range]] walks through
each one, and `DEPLOYMENT-GUIDE.md` inside the export is the same guide offline.

If the panel shows errors rather than steps, the topology has something the
compiler will not build. Each finding says what to fix and where; [[Validation]]
explains how to read them.

## Skip the canvas

From a source checkout (see Run from source), compile a shipped blueprint from the command line with the same compiler:

    redstackpro compile frontend/public/goad/goad-light.json -o export

The command line defaults to GCP. Pass `--provider aws` or `--provider azure` for
the other clouds, and `--hostname <your domain>` for a blueprint with a redirector.
`-o` replaces the folder it writes to, but refuses one that holds
`terraform/terraform.tfstate` or a key in `keys/`, so a recompile cannot delete a
deployed range's state and key: pick a new folder, or pass `--force` to replace it
anyway.

## What the export contains

A complete working directory you extract to its own folder and run from there:

- `DEPLOYMENT-GUIDE.md` at the export root: the step-by-step deploy guide for this export. Open it first.
- Terraform for the cloud (a root module and `modules/`)
- Ansible for everything that happens on the hosts
- `deploy.tfvars` at the export root: the one file you edit before deploying. `deploy.sh` copies it into `terraform/terraform.tfvars` at apply time.
- `deploy.sh` (and `deploy.ps1` for Windows PowerShell) to apply and provision
- `manage.sh` (and `manage.ps1`) with `status`, `start`, `stop`, and `teardown` to check on, pause, resume, and tear down the range; run it with no command for its help screen
- a mode-named briefing (`DEFENSE-BRIEFING.md` for a defense range, `OFFENSE-BRIEFING.md` for attack infrastructure) with the credentials and what is planted where
- `verify.py`, to check the deployed range: `python verify.py stack .` (the range over SSH from the jumpbox) and, on attack infrastructure, `python verify.py doors .` (the redirector front doors, from outside). It needs PyYAML (`python -m pip install pyyaml`). Use `python3` in place of `python` on macOS and Linux; [[Deploying a Range]] covers a pip that refuses the install.

See [[Deploying a Range]] for the deploy flow.
