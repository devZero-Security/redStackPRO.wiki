<!-- markdownlint-disable MD033 MD041 -->

![redStackPRO: red team infrastructure and cyber ranges](banner.png)

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-3B9EFF" alt="MIT license">
  <img src="https://img.shields.io/github/v/release/devZero-Security/redStackPRO?color=CF2127&label=version" alt="latest version">
  <img src="https://img.shields.io/badge/providers-GCP%20%7C%20AWS%20%7C%20Azure-3B9EFF" alt="providers GCP, AWS, and Azure">
  <img src="https://img.shields.io/badge/status-prerelease%20beta-A97BFF" alt="status prerelease beta">
  <img src="https://img.shields.io/badge/exports-Terraform%20%2B%20Ansible-844FBA?logo=terraform&logoColor=white" alt="Terraform and Ansible">
</p>

# redStackPRO Wiki

> A visual canvas for red team infrastructure and cyber ranges. Compose a topology,
> export a complete, runnable working directory of Terraform and Ansible, and deploy
> it from your own machine. **redStackPRO never holds your cloud credentials.**

> [!IMPORTANT]
> **redStackPRO is in prerelease (beta).** Features are still moving before 1.0.
> GCP, AWS, and Azure are tested end to end; Proxmox and ESXi are on the roadmap.
> Expect rough edges, and pin to a released version if you need stability.
>
> **Hit a rough edge, or have feedback?** Open an issue at
> [Issues](https://github.com/devZero-Security/redStackPRO/issues/new/choose). If it was a
> deploy, attach the scrubbed `logs/deploy-*.log` the run wrote (it records versions,
> provider, and where it stopped, with secrets removed) so it can be analyzed fast. Your
> reports shape the release.

redStackPRO is a validation range for TTPs and tooling at production-operations level.
Built for rehearsing operations, not teaching them from scratch. The shipped labs come
with their solutions, because those are operator validation references.

> [!IMPORTANT]
> **The export is the boundary.** The canvas generates files; you run them under your
> own credentials. redStackPRO never deploys anything and never holds your cloud
> credentials or keys.

---

## 🚀 Start here

| Step | Page | What you do |
| ---- | ---- | ----------- |
| 1 | **[[Getting Started]]** | Run the canvas in Docker or from source, build your first topology |
| 2 | **[[Cloud Prerequisites]]** | Cloud permissions, local tools, and auth, before you deploy |
| 3 | **[[Concepts]]** | The canvas, the topology, and the export-only model |
| 4 | **[[Deploying a Range]]** | The SSH key, the variables, and the deploy flow |
| 5 | **[[Managing a Range]]** | Status, stop and start, operators, and teardown |
| 6 | **[[Providers]]** | The GCP, AWS, Azure, Proxmox, and ESXi support matrix |
| 7 | **[[Labs]]** | The shipped ranges and attack blueprints, what each one covers, and each range's walkthrough |

> [!TIP]
> Driving it from code or your own choice of agent? See **[[Automation and Agents]]**.

---

## 🧭 Status

Prerelease. The pipeline works end to end: a
topology compiles to Terraform and Ansible, and the export deploys.

- **GCP, AWS, and Azure** are supported and tested end to end, for both target
  ranges and attack infrastructure.
- **Proxmox and ESXi** are on the roadmap, not yet supported.

See [[Providers]] for the full matrix and the notes on each.

## ⚡ Two ways to run

    docker compose up                    # http://127.0.0.1:8000

Or from source with Python 3.11+ and Node 24. See [[Getting Started]].

---

## 📚 Reference

<details>
<summary>All wiki pages</summary>

| Page | What it covers |
| ---- | -------------- |
| [[Getting Started]] | Install, run the canvas, first topology |
| [[Cloud Prerequisites]] | Cloud permissions and local tools, before you deploy |
| [[Concepts]] | Canvas, topology, export-only model |
| [[Library and Blueprints]] | Blueprints, saving, publishing, and cloning |
| [[Deploying a Range]] | SSH key, variables, deploy flow |
| [[Managing a Range]] | Status, stop and start, operators, teardown |
| [[Providers]] | Support matrix and per-provider notes |
| [[Labs]] | The shipped ranges |
| [[Redirectors and Cover Stories]] | The attack side |
| [[Validation]] | The findings the canvas raises |
| [[Automation and Agents]] | Driving redStackPRO from code or an agent |
| [[FAQ]] | Common questions |

</details>

---

## The reference manual

This wiki is the operator guide: how to do things, in order, with the screens you
will be looking at. When you want the whole picture of something rather than the
steps, the manual in the repo carries the full detail.

| | |
| --- | --- |
| [docs/architecture.md](https://github.com/devZero-Security/redStackPRO/blob/main/docs/architecture.md) | How the pipeline fits together |
| [docs/schema.md](https://github.com/devZero-Security/redStackPRO/blob/main/docs/schema.md) | The topology document, field by field |
| [docs/validation.md](https://github.com/devZero-Security/redStackPRO/blob/main/docs/validation.md) | Every finding code and its exact text |
| [docs/cloud-prerequisites.md](https://github.com/devZero-Security/redStackPRO/blob/main/docs/cloud-prerequisites.md) | Permissions, quotas, resource providers, sizes |

---

## License

MIT. The GOAD range blueprints are derived from
[GOAD](https://github.com/Orange-Cyberdefense/GOAD) and carry GPLv3.

A devZero Security Project.
