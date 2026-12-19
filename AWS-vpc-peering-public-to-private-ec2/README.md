# AWS VPC Peering Lab

A hands-on lab that connects **two VPCs with non-overlapping CIDR blocks** using an AWS **VPC Peering Connection**, then proves private connectivity by SSH-ing from an EC2 instance in one VPC to a private-only EC2 instance in the other using **SSH agent forwarding**.

> 🔒 Account IDs, ARNs, public IP addresses, key fingerprints and local usernames in the screenshots have been blurred.

---

## Table of Contents
1. [Architecture](#architecture)
2. [Lab Summary](#lab-summary)
3. [Step 1 – Create the VPCs](#step-1--create-the-vpcs)
4. [Step 2 – Create the Peering Connection](#step-2--create-the-peering-connection)
5. [Step 3 – Update Route Tables](#step-3--update-route-tables)
6. [Step 4 – Launch the EC2 Instances](#step-4--launch-the-ec2-instances)
7. [Step 5 – Test Connectivity](#step-5--test-connectivity)
8. [Key Learnings](#key-learnings)
9. [Troubleshooting Checklist](#troubleshooting-checklist)
10. [Cleanup](#cleanup)

---

## Architecture

```mermaid
flowchart LR
    Internet((Internet)) --- IGW[Internet Gateway]
    subgraph R["Region: ap-south-1 (Mumbai)"]
        subgraph VPC1["my-vpc-test — 192.168.0.0/24"]
            IGW --- PUB["my-subnet-public<br/>192.168.0.0/28 · ap-south-1a<br/>EC2 'test' · 192.168.0.6"]
        end
        subgraph VPC2["my-vpc-test1 — 172.16.0.0/24"]
            PRV["my-private-subnet-1-vpc1<br/>172.16.0.16/28 · ap-south-1b<br/>EC2 'test1' · 172.16.0.27"]
        end
        PUB <-->|"VPC Peering (pcx-028c…010c)"| PRV
    end
```

## Lab Summary

| Component | VPC 1 (Requester) | VPC 2 (Accepter) |
|---|---|---|
| Name | `my-vpc-test` | `my-vpc-test1` |
| VPC ID | `vpc-037ff5c6c3dbce8fb` | `vpc-0001ca690f62a92f8` |
| CIDR | `192.168.0.0/24` | `172.16.0.0/24` |
| Subnet | `my-subnet-public` (`192.168.0.0/28`) | `my-private-subnet-1-vpc1` (`172.16.0.16/28`) |
| Availability Zone | ap-south-1a | ap-south-1b |
| Route table | `MY-ROUTE-IGW` | `my-route-local` |
| EC2 instance | `test` (t2.nano) | `test1` (t2.nano) |
| Private IP | `192.168.0.6` | `172.16.0.27` |
| Public IP | Yes (auto-assigned) | None |

**Peering connection:** `VPC to VPC1` (`pcx-028c21d03a102010c`) — same account, same region, auto-accept enabled, status **Active**.

**Route tables**

| Route table | Destination | Target |
|---|---|---|
| `MY-ROUTE-IGW` (VPC 1, public) | `192.168.0.0/24` | local |
| | `172.16.0.0/24` | `pcx-028c21d03a102010c` |
| | `0.0.0.0/0` | Internet Gateway |
| `my-route-local` (VPC 2, private) | `172.16.0.0/24` | local |
| | `192.168.0.0/24` | `pcx-028c21d03a102010c` |

---

## Step 1 – Create the VPCs

Two VPCs are created with **non-overlapping CIDR ranges** (a hard requirement for peering). DNS hostnames and DNS resolution are enabled on both.

**VPC 1 – `my-vpc-test` (192.168.0.0/24)**

![VPC 1 details](screenshots/01-vpc-test-details.png)

**VPC 2 – `my-vpc-test1` (172.16.0.0/24)**

![VPC 2 details](screenshots/02-vpc-test1-details.png)

## Step 2 – Create the Peering Connection

*VPC Dashboard → Peering connections → Create peering connection*

- Requester: `my-vpc-test`
- Accepter: `my-vpc-test1` (same account, same region)
- **Auto accept** the peering connection enabled
- Tag: `Name = VPC to VPC1`

![Create peering connection](screenshots/03-peering-connection-create.png)

Once created, the connection status shows **Active**:

![Peering connection active](screenshots/04-peering-connection-active.png)

## Step 3 – Update Route Tables

A peering connection alone does not route traffic. **Each VPC's route table needs a route to the other VPC's CIDR via the peering connection.**

**Public subnet (VPC 1)** – `MY-ROUTE-IGW`

![Public subnet route table](screenshots/05-public-subnet-route-table.png)

Added route `172.16.0.0/24 → Peering Connection (pcx-028c21d03a102010c)`:

![Edit public routes](screenshots/06-public-route-table-edit.png)

**Private subnet (VPC 2)** – `my-route-local`

![Private subnet route table](screenshots/07-private-subnet-route-table.png)

Added route `192.168.0.0/24 → Peering Connection (pcx-028c21d03a102010c)`:

![Edit private routes](screenshots/08-private-route-table-edit.png)

## Step 4 – Launch the EC2 Instances

**`test` – public subnet, VPC 1** (private IP `192.168.0.6`, has a public IPv4 address)

![Public EC2 instance](screenshots/09-ec2-public-instance.png)

**`test1` – private subnet, VPC 2** (private IP `172.16.0.27`, **no** public IP)

![Private EC2 instance](screenshots/10-ec2-private-instance.png)

## Step 5 – Test Connectivity

The private instance has no public IP, so it is reachable only through the peering connection. SSH agent forwarding lets us hop from `test` to `test1` **without copying the private key onto the public instance**.

**5.1 – Load keys into the SSH agent (local machine)**

```bash
ssh-add -l                      # list loaded keys
ssh -A ec2-user@<PUBLIC_IP>     # -A = forward the agent
```

![ssh-add and SSH to public instance](screenshots/11-ssh-agent-keys.png)

**5.2 – Confirm you are on the public instance (192.168.0.6)**

```bash
ip a
```

![Public instance ip a](screenshots/12-ssh-public-instance-ip.png)

**5.3 – SSH from the public instance to the private instance over the peering connection**

```bash
ssh ec2-user@172.16.0.27
ip a
```

The prompt changes to `ip-172-16-0-27` and `enX0` shows `172.16.0.27/28` — traffic crossed the VPC peering link using private IPs only. ✅

![SSH to private instance](screenshots/13-ssh-private-instance.png)

---

## Key Learnings

- Peered VPCs **must not have overlapping CIDR blocks**.
- Peering is **non-transitive** — VPC A ↔ B and B ↔ C does not give A ↔ C.
- **Both sides need routes** to the peer's CIDR; otherwise traffic is one-way and fails.
- Security groups and NACLs must also allow the traffic (SSH/22 or ICMP from the peer CIDR).
- Traffic stays on the AWS private network — no IGW, NAT or VPN is needed between the VPCs.
- `ssh -A` (agent forwarding) avoids storing private keys on bastion/jump hosts.

## Troubleshooting Checklist

- [ ] Peering connection status is **Active** (accepted)
- [ ] Route to the peer CIDR exists in **both** route tables
- [ ] Route tables are associated with the correct subnets
- [ ] Security group on `test1` allows inbound SSH (22) from `192.168.0.0/24`
- [ ] NACLs allow inbound/outbound traffic between the CIDRs
- [ ] CIDR blocks do not overlap
- [ ] Key is loaded in the agent (`ssh-add -l`) and `-A` is used

## Cleanup

To avoid charges, remove resources in this order:

1. Terminate both EC2 instances
2. Delete the peering connection
3. Delete the custom route tables / subnets
4. Detach and delete the Internet Gateway
5. Delete both VPCs

---

## Tools & Services

`AWS VPC` · `VPC Peering` · `Route Tables` · `EC2 (Amazon Linux 2023)` · `Internet Gateway` · `SSH Agent Forwarding`

## Author

**tracertanurag** — [GitHub](https://github.com/tracertanurag)
