# Providers

Node kinds declare what they need (a public IP, a Windows image, nested virt, private
DNS). Providers declare what they can do. The canvas warns at design time when a
topology asks for something a target cannot deliver, which is what keeps one provider
from forking into many.

## Support matrix

| Provider | Target ranges | Attack infrastructure |
|----------|---------------|-----------------------|
| GCP      | Tested | Tested |
| AWS      | Tested | Tested |
| Azure    | Roadmap | Roadmap |
| Proxmox  | Roadmap | Roadmap |
| ESXi     | Roadmap | Roadmap |

GCP and AWS are tested end to end for both target ranges and attack infrastructure.
Azure, Proxmox and ESXi are planned, not yet supported.

## On the roadmap

Each planned provider has a gap to close first:

- **Azure** needs a peering module for the attack side.
- **Proxmox** and **ESXi** cannot allocate a public address on their own, so redirector
  reachability there depends on a network redStackPRO does not control.

## Exposure

Exposure is a ceiling, not a default. A segment declares how exposed its hosts may be,
and the compiler will not emit a host more exposed than its segment allows. If a host
asks for a public address in a segment that permits none, the validator raises `EXP005`
rather than deploying something that reads as exposed and is actually unreachable.
See [[Validation]].
