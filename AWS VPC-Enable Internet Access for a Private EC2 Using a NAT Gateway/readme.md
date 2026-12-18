# AWS VPC: Enable Internet Access for a Private EC2 Using a NAT Gateway

A hands-on AWS networking lab showing how to let an EC2 instance in a **private subnet** access the internet for package downloads, operating-system updates, and outbound API requests—without assigning the instance a public IP address.

## Architecture Overview

                       INTERNET
                           |
                           |
                  +------------------+
                  | Internet Gateway |
                  |      (IGW)       |
                  +------------------+
                           |
                           |
        +--------------------------------------+
        |               AWS VPC                |
        |              192.168.0.0/24              |
        |                                      |
        |   +------------------------------+   |
        |   |         PUBLIC SUBNET        |   |
        |   |      192.168.0.0/28          |   |
        |   |                              |   |
        |   |   +----------------------+   |   |
        |   |   |     NAT Gateway      |   |   |
        |   |   |     Elastic IP       |   |   |
        |   |   +----------------------+   |   |
        |   |                              |   |
        |   |   +----------------------+   |   |
        |   |   |      Public EC2      |   |   |
        |   |   |    (Bastion Host)    |   |   |
        |   |   +----------------------+   |   |
        |   +--------------|---------------+   |
        |                  |                   |
        |                  |                   |
        |   +--------------|---------------+   |
        |   |        PRIVATE SUBNET        |   |
        |   |      192.168.0.16/28         |   |
        |   |                              |   |
        |   |   +----------------------+   |   |
        |   |   |      Private EC2     |   |   |
        |   |   |     No Public IP     |   |   |
        |   |   +----------------------+   |   |
        |   +------------------------------+   |
        |                                      |
        +--------------------------------------+

          SSH: Public EC2 → Private EC2

          INTERNET: Private EC2 → NAT Gateway
                    → IGW → Internet

### Traffic flow

1. The private EC2 instance initiates a connection to an internet destination.
2. The private subnet's route table sends the traffic to the NAT Gateway.
3. The public NAT Gateway translates the instance's private source address to the NAT Gateway's Elastic IP.
4. The public subnet's route table sends the traffic to the Internet Gateway.
5. The response returns through the NAT Gateway, which forwards it to the private EC2 instance.

A public NAT Gateway allows connections initiated from the private subnet. It does **not** permit unsolicited inbound connections from the internet to the private EC2 instance.

## 1. Objective

Configure internet access for a private EC2 instance so it can:

- Download operating-system updates and security patches.
- Access external package repositories.
- Make outbound connections to internet services.

**Security requirement:** The private EC2 instance must not be directly reachable from the public internet.

## 2. Lab network configuration

| Component | Example configuration |
|---|---|
| VPC | `192.168.0.0/24` |
| Public subnet | `192.168.0.0/28` |
| Private subnet | `192.168.0.16/28` |
| Public EC2 (bastion) | `192.168.0.10` (example private address) |
| Private EC2 | `192.168.0.20` (example private address; no public IP) |
| Internet Gateway | Attached to the VPC |
| NAT Gateway | Public NAT Gateway in the public subnet |
| Elastic IP | Associated with the NAT Gateway |

> The IP addresses above are examples. Your actual EC2 private addresses, subnet IDs, NAT Gateway ID, and Elastic IP will differ.

VPC  <img width="1896" height="846" alt="image" src="https://github.com/user-attachments/assets/0159a2c5-ee15-4daa-9abd-c4049f4e8f65" />

Public Subnet  <img width="1906" height="846" alt="image" src="https://github.com/user-attachments/assets/69e2a623-a947-4cba-964d-4d14440dadda" />

Private Subnet <img width="1912" height="827" alt="image" src="https://github.com/user-attachments/assets/2c6d6cfc-84ea-4e95-9e86-84afda1dcafe" />




## 3. Prerequisites

- A VPC with public and private subnets.
- An Internet Gateway attached to the VPC.
- A public route table associated with the public subnet.
- A private route table associated with the private subnet.
- A public EC2 instance available as a bastion host, if you plan to SSH into the private instance through it.
- Appropriate SSH key access and security-group rules.

## 4. Step 1 — Create a public NAT Gateway

1. Open **AWS Management Console → VPC → NAT Gateways**.
2. Select **Create NAT Gateway**.
3. Enter the following settings:

| Setting | Value |
|---|---|
| Name | `My-NAT-Gateway` |
| Subnet | Public subnet (`10.0.1.0/24`) |
| Connectivity type | Public |
| Elastic IP allocation | Allocate an Elastic IP |

4. Create the NAT Gateway.
5. Wait until its state becomes **Available**.

**Important:** A public NAT Gateway must be placed in a public subnet. That subnet must have a route to an Internet Gateway. The NAT Gateway also needs an Elastic IP.
<img width="1887" height="826" alt="Screenshot 2026-12-10 132537" src="https://github.com/user-attachments/assets/06c61645-288b-4817-bbcb-c2777bc5e384" />


## 5. Step 2 — Configure the public route table

Navigate to **VPC → Route Tables → select the public route table → Routes → Edit routes**.

Ensure these routes exist:

| Destination | Target |
|---|---|
| `191.168.0.0/24` | `local` |
| `0.0.0.0/0` | Internet Gateway (`igw-...`) |

<img width="1672" height="520" alt="image" src="https://github.com/user-attachments/assets/d124e2be-742e-485d-878d-568dcd5c042a" />

<img width="1905" height="506" alt="image" src="https://github.com/user-attachments/assets/dba3707d-b2a6-41a7-88c7-6b174c1d6028" />



Associate this route table with the **public subnet**. This route lets the NAT Gateway reach internet destinations through the Internet Gateway.

## 6. Step 3 — Configure the private route table

Navigate to **VPC → Route Tables → select the private route table → Routes → Edit routes**.

Add or verify:

| Destination | Target |
|---|---|
| `192.168.0.0/24` | `local` |
| `0.0.0.0/0` | NAT Gateway (`nat-...`) |

<img width="1906" height="552" alt="image" src="https://github.com/user-attachments/assets/e88faf6c-ded1-47d6-9a49-4eea20047bc7" />

<img width="1575" height="247" alt="Screenshot 2026-12-10 132034" src="https://github.com/user-attachments/assets/4113fbf0-6d50-44ea-b3a3-b87e0069d6fd" />



Associate this route table with the **private subnet**. The default route sends traffic for destinations outside the VPC to the NAT Gateway.

## 7. Step 4 — Verify subnet associations

In **VPC → Route Tables → Subnet associations**, verify:

- Public subnet → public route table (default route to the Internet Gateway).
- Private subnet → private route table (default route to the NAT Gateway).

Do not rely only on the route table names. Check the actual subnet associations and route targets.

## 8. Step 5 — Configure security groups and network ACLs

### Private EC2 security group

For a basic patching lab, allow outbound web traffic:

| Type | Protocol | Port | Destination |
|---|---|---:|---|
| HTTPS | TCP | 443 | `0.0.0.0/0` |
| HTTP | TCP | 80 | `0.0.0.0/0` |

You can retain the default allow-all outbound rule for a temporary lab, or restrict egress to the destinations and ports your environment requires.

No inbound rule from the internet is required for outbound patch downloads. If you connect through a bastion host, allow SSH (TCP 22) to the private EC2 **from the bastion host's security group**. Do not open SSH to `0.0.0.0/0`.

Security groups are stateful, so response traffic for an allowed outbound connection is automatically permitted. Network ACLs are stateless; ensure their inbound and outbound rules permit the required traffic, including return/ephemeral ports.

## 9. Step 6 — Connect to the private EC2 through the bastion

From your workstation, connect to the public EC2 using your key. Then connect from the public EC2 to the private EC2 using its private IP:

```bash
ssh -i /path/to/key.pem ec2-user@<PUBLIC_EC2_PUBLIC_IP>
ssh ec2-user@10.0.2.10
```

For Ubuntu instances, the default SSH username is commonly `ubuntu` rather than `ec2-user`. Use the correct username and key permissions for your AMI. If the key is not present on the bastion, use a secure agent-forwarding or managed access approach rather than copying private keys onto servers.

## 10. Step 7 — Test internet connectivity from the private EC2

Run these commands **on the private EC2 instance**.

### Check DNS resolution

```bash
nslookup google.com
```
<img width="580" height="682" alt="Screenshot 2026-12-10 132803" src="https://github.com/user-attachments/assets/f629c853-4b0b-41d6-ad41-e40a682c7b39" />

### Test HTTPS connectivity

```bash
curl -I https://google.com
```

### Check the observed public IPv4 address

```bash
curl https://checkip.amazonaws.com
```
<img width="637" height="76" alt="Screenshot 2026-12-10 132905" src="https://github.com/user-attachments/assets/e2cefe65-2d5b-4e3f-a6c8-fe31d852e87f" />

<img width="1891" height="248" alt="Screenshot 2026-12-10 132839" src="https://github.com/user-attachments/assets/48bb5d4c-afd8-4301-bf24-05fe71b4bd5a" />

**Expected result:** The public IPv4 address returned should be the Elastic IP associated with the public NAT Gateway (assuming this is the instance's egress path and no other proxy or egress device is in use).

The private EC2 instance continues to use its private IP for communication inside the VPC. It does not need a public IP address.

## 11. Step 8 — Update the operating system

Choose the commands that match the operating system installed on your EC2 instance.

### Amazon Linux 2023

```bash
sudo dnf check-update
sudo dnf upgrade -y
```

<img width="1907" height="211" alt="Screenshot 2026-12-10 132958" src="https://github.com/user-attachments/assets/04d4a232-8e11-4686-8498-38fb6a4fd617" />


### Ubuntu

```bash
sudo apt update
sudo apt upgrade -y
```

The instance can now retrieve packages and updates through the NAT Gateway, provided DNS, routing, security groups, network ACLs, and repository access are configured correctly.

## 12. NAT Gateway vs. Internet Gateway

| Feature | Internet Gateway | Public NAT Gateway |
|---|---|---|
| Main purpose | Provides internet connectivity for appropriately addressed and routed VPC resources | Enables private-subnet resources to initiate outbound internet connections |
| Placement | Attached to the VPC | Deployed in a subnet (for public NAT, use a public subnet) |
| Public IPv4 | Works with public IPv4 addressing on the resource | Uses an Elastic IP for internet communication |
| Unsolicited inbound access | Possible when routing, addressing, and security controls allow it | Not supported for private instances through the NAT Gateway |
| Typical use | Public-facing EC2 resources | Private EC2 instances needing outbound access |

## 13. Troubleshooting checklist

| Symptom | What to check |
|---|---|
| Private EC2 cannot reach the internet | Private subnet association and `0.0.0.0/0` route to the NAT Gateway |
| NAT Gateway is not available | NAT Gateway state, subnet selection, and Elastic IP allocation |
| NAT Gateway cannot reach the internet | Public subnet route table has `0.0.0.0/0` → Internet Gateway; NAT Gateway is in that subnet |
| DNS resolution fails | VPC DNS support/hostnames settings, instance resolver configuration, and DNS traffic rules |
| HTTPS connection fails | Outbound security-group rule, network ACL return traffic, route tables, and destination availability |
| Wrong public IP is returned | Confirm the private route points to the expected NAT Gateway and check for other egress paths/proxies |
| SSH to private EC2 fails | Bastion-to-private route, SSH inbound rule from bastion SG, OS username, key, and host firewall |

## 14. Key takeaways

- A public NAT Gateway is deployed in a public subnet and uses an Elastic IP.
- The public subnet's default route points to the Internet Gateway.
- The private subnet's default route points to the NAT Gateway.
- The private EC2 instance does not need a public IP address for outbound internet access through NAT.
- NAT Gateway supports connections initiated by private resources; it does not provide unsolicited inbound access to them.
- NAT Gateway is useful for patching, package downloads, and outbound API access.
- NAT Gateways incur charges while provisioned and for data processed; delete lab resources when they are no longer needed.

## 15. Interview questions

**Q1. Why do we use a NAT Gateway?**  
A NAT Gateway allows resources in a private subnet to initiate connections to external networks without assigning those resources public IP addresses.

**Q2. Where should a public NAT Gateway be created?**  
In a public subnet whose route table has a default route to an Internet Gateway. A public NAT Gateway also requires an Elastic IP.

**Q3. Does a private EC2 instance need a public IP to access the internet through NAT Gateway?**  
No. The NAT Gateway performs source network address translation for outbound internet traffic.

**Q4. Why do we add `0.0.0.0/0` to the private route table?**  
It directs traffic destined for addresses outside the VPC to the NAT Gateway.

**Q5. Can an internet host initiate a new connection to a private EC2 instance through a public NAT Gateway?**  
No. A public NAT Gateway allows return traffic for connections initiated from the private subnet, not unsolicited inbound connections.

**Q6. Why does the NAT Gateway need to be in a public subnet?**  
Because it needs a route through the Internet Gateway to communicate with internet destinations.

## Lab completion checklist

- [ ] Public NAT Gateway created and state is `Available`.
- [ ] Elastic IP associated with the NAT Gateway.
- [ ] Public route table has `0.0.0.0/0` → Internet Gateway.
- [ ] Private route table has `0.0.0.0/0` → NAT Gateway.
- [ ] Public and private subnets use the intended route tables.
- [ ] Private EC2 has no public IPv4 address.
- [ ] DNS and HTTPS tests succeed from the private EC2.
- [ ] Public IP check returns the NAT Gateway Elastic IP.
- [ ] OS package update completes successfully.

**Lab status:** Completed (after all checks above pass).

**Topics covered:** AWS VPC, public and private subnets, Internet Gateway, NAT Gateway, Elastic IP, route tables, security groups, network ACLs, bastion access, EC2 internet connectivity, and Linux patch management.

---


