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

## AWS quotas and regional planning

AWS quotas are per region, and a compile does not check them against your account.
Scope them before you deploy, so an apply does not fail partway and leave partial
infrastructure running and billing. Every item below is per region: a new region
means re-checking these.

### Elastic IPs

The AWS default is 5 Elastic IPs per region (Service Quotas code `L-0263D0A3`,
"EC2-VPC Elastic IPs"). The export allocates one for each host that takes a public
address (the jumpbox and, on the attack side, the redirector) and one for each
network that builds a NAT gateway.

| Range            | Elastic IPs | What takes them                  |
|------------------|-------------|----------------------------------|
| Defense/AD range | about 2     | jumpbox, NAT gateway             |
| Offense range    | about 3     | jumpbox, redirector, NAT gateway |

At the default of 5, a region holds only one or two concurrent ranges. Request an
increase per region in advance:

    aws service-quotas request-service-quota-increase --service-code ec2 --quota-code L-0263D0A3 --desired-value <n> --region <region>

An EIP shortfall surfaces at provisioning, after the instances are already up, so a
failed apply leaves them running. Destroy the partial range explicitly (the teardown
command in the briefing) rather than leaving it to bill.

### vCPUs

AWS caps running On-Demand instance vCPUs per region under "Running On-Demand
Standard (A, C, D, H, I, M, R, T, Z) instances". Hosts are mostly `t3.large` and
`t3.medium` (2 vCPU each), so a large AD range (for example full GOAD plus a SIEM)
can exceed the default. Check the quota and raise it before large deploys.

### Kali Marketplace subscription

If a topology includes a Kali operator, the Kali AMI needs a one-time Marketplace
subscription on the account, and it is per region. redStackPRO generates code and
never performs account actions, so you subscribe once per region you deploy Kali
into.

### Key pair name

An EC2 key pair name is region-global (unique per region across the account). The
export names the key pair from the topology prefix (`var.key_name` defaults to
`<prefix>-key`), so two ranges with the same prefix in one region collide on it.
Keep the topology prefix unique per range.

## Exposure

Exposure is a ceiling, not a default. A segment declares how exposed its hosts may be,
and the compiler will not emit a host more exposed than its segment allows. If a host
asks for a public address in a segment that permits none, the validator raises `EXP005`
rather than deploying something that reads as exposed and is actually unreachable.
See [[Validation]].
