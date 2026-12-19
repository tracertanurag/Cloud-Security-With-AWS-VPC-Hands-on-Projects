# Connect to a Private EC2 Instance from a Public EC2 Instance (Bastion Host).

> **Lab objective:** Connect securely from a Windows workstation to a private EC2 instance by first connecting to a public EC2 instance that acts as a bastion host.
>
> **Important:** The architecture image and command examples in this guide are illustrative. They are not screenshots captured from your AWS account. Replace the optional screenshot placeholders with your own AWS Console screenshots after completing the lab.

## 1. Architecture

                 YOUR WINDOWS MACHINE
                         |
                         |
                    SSH (Port 22)
                         |
                         |
                 INTERNET GATEWAY
                         |
                         |
        +--------------------------------------+
        |              AWS VPC                 |
        |              192.168.0.0/24          |
        |                                      |
        |       PUBLIC SUBNET                  |
        |        192.168.0.0/28                |
        |                                      |
        |       +------------------+           |
        |       |    Public EC2    |           |
        |       |   Bastion Host   |           |
        |       |                  |           |
        |       | Private IP       |           |
        |       | 192.168.0.10     |           |
        |       | Public IP        |           |
        |       +------------------+           |
        |                |                     |
        |                | SSH (Port 22)       |
        |                | Private IP          |
        |                |                     |
        |       PRIVATE SUBNET                 |
        |        192.168.0.16/28               |
        |                                      |
        |       +------------------+           |
        |       |   Private EC2    |           |
        |       |                  |           |
        |       | Private IP       |           |
        |       | 192.168.0.20/28  |           |
        |       | No Public IP     |           |
        |       +------------------+           |
        |                                      |
        +--------------------------------------+
### Example network configuration

| Component | Example configuration |
|---|---|
| VPC | `192.168.0.0/24` |
| Public subnet | `192.168.0.0/28` |
| Private subnet | `192.168.0.16/28` |
| Public EC2 private IP | `192.168.0.10` |
| Public EC2 public IP | `13.x.x.x` (example only) |
| Private EC2 private IP | `192.68.0.20` |
| SSH | TCP `22` |

Both instances are in the same VPC. The VPC's automatically created **local route** allows traffic between the VPC subnets, subject to security groups and network ACLs.

## 2. Understand the traffic flow

1. The administrator connects from Windows to the public EC2 using its public IPv4 address.
2. The public EC2 acts as the **bastion host** (also called a jump server).
3. From the bastion host, an SSH connection is made to the private EC2 using its private IPv4 address.
4. The private EC2 does not need a public IP address for this connection.

## 3. Step 1 — Verify the VPC and subnets

1. Open **AWS Console → VPC → Your VPCs**.
2. Confirm the VPC CIDR is `192.168.0.0/24` (or note your actual CIDR).
3. Open **VPC → Subnets**.
4. Confirm that the public and private subnets belong to the same VPC.

Example:

```text
VPC: 192.168.0.0./24
├── Public subnet:  192.168.0.0/28
│   └── Public EC2 / Bastion
└── Private subnet: 192.168.0.16/28
    └── Private EC2
```

**Screenshot :** VPC details showing the VPC ID and CIDR, plus the subnet list showing both subnets and their VPC association.

<img width="1643" height="738" alt="Screenshot 2026-12-09 191121" src="https://github.com/user-attachments/assets/54244780-b998-4e27-b61d-60c8513d41ef" />


## 4. Step 2 — Check the public route table

1. Open **VPC → Route Tables**.
2. Select the route table associated with the public subnet.
3. Open the **Routes** tab.
4. Verify these routes:

| Destination | Target |
|---|---|
| VPC CIDR (for example, `192.168.0.0/24`) | `local` |
| `0.0.0.0/0` | Internet Gateway (`igw-...`) |

5. Open **Subnet associations** and confirm the public subnet is associated with this route table.

The route to the Internet Gateway, together with a public IPv4 address and suitable security rules, enables the public EC2 instance to communicate with the internet.

**Screenshot :** Public route table showing both the `local` route and the default route to the Internet Gateway.

 <img width="1657" height="528" alt="Screenshot 2026-12-10 130136" src="https://github.com/user-attachments/assets/1c732361-9666-4951-9f3f-3b513e9c3c6e" />


## 5. Step 3 — Check the private route table

1. Open **VPC → Route Tables**.
2. Select the route table associated with the private subnet.
3. Verify the VPC local route:

| Destination | Target |
|---|---|
| VPC CIDR (for example, `192.168.0.0/24`) | `local` |

A NAT Gateway is **not required** for SSH communication from the public EC2 to the private EC2 within the same VPC. A NAT Gateway is used for private-subnet resources that need outbound internet access, such as downloading operating-system updates.

**Screenshot :** Private route table showing the local route and private subnet association.

<img width="1637" height="417" alt="image" src="https://github.com/user-attachments/assets/4c8a2c23-ed63-4314-8ef5-cd2502375b7f" />


## 6. Step 4 — Configure security groups

Security groups are stateful virtual firewalls attached to network interfaces.

### 6.1 Public EC2 security group

Add or verify this inbound rule:

| Type | Protocol | Port | Source |
|---|---|---:|---|
| SSH | TCP | 22 | Your public IP `/32` |

For a basic lab, the default outbound rule allowing all traffic is sufficient. If outbound access is restricted, allow TCP 22 to the private EC2 security group.

### 6.2 Private EC2 security group

Add this inbound rule:

| Type | Protocol | Port | Source |
|---|---|---:|---|
| SSH | TCP | 22 | Public EC2 security group ID |

For example, use the actual security group ID attached to the bastion host as the source, such as `sg-0123456789abcdef`. Do not use the example ID literally.

This allows SSH connections from network interfaces associated with the bastion host security group. Keep outbound rules sufficient for the private EC2's required responses and operations; the default allow-all outbound rule is acceptable for this lab.

**Security note:** Restrict SSH from the internet to your own public IP address. Do not open port 22 to `0.0.0.0/0` unless there is a specific, controlled reason.


## 7. Step 5 — Verify both EC2 instances

Open **EC2 → Instances** and check:

### Public EC2
- Instance state is `Running`.
- It is in the public subnet.
- It has a public IPv4 address.
- The expected bastion security group is attached.
- You have the correct login username and SSH key.

### Private EC2
- Instance state is `Running`.
- It is in the private subnet.
- Its private IPv4 address is available.
- It does not need a public IPv4 address.
- The private security group allows SSH from the bastion security group.

Example values:

```text
Public EC2
Private IP: 192.168.0.10
Public IP:  13.x.x.x

Private EC2
Private IP: 192.168.0.20
Public IP:  None required
```



## 8. Step 6 — Connect from Windows to the public EC2

Open PowerShell and move to the folder containing your PEM key:

```powershell
cd $HOME\Downloads
```

For Amazon Linux:

```powershell
ssh -i "mykey.pem" ec2-user@PUBLIC-EC2-PUBLIC-IP
```

For Ubuntu:

```powershell
ssh -i "mykey.pem" ubuntu@PUBLIC-EC2-PUBLIC-IP
```

Replace the example public IP with the actual public IPv4 address of your bastion host.

After successful authentication, you should have a shell on the public EC2.

**Screenshot ** PowerShell showing a successful SSH login to the public EC2.  `<img width="1675" height="747" alt="Screenshot 2026-12-09 183549" src="https://github.com/user-attachments/assets/c4d60adc-bd52-454a-9570-fb50ef8758a1" />


## 9. Step 7 — Connect from the public EC2 to the private EC2

### Recommended for this lab: SSH agent forwarding

Agent forwarding lets the bastion host use your local SSH agent for authentication without copying your private key onto the bastion host. Use it only with a bastion host you trust.

#### A. Start the Windows SSH agent

Open PowerShell as Administrator:

```powershell
Set-Service ssh-agent -StartupType Automatic
Start-Service ssh-agent  
```

Add your key:

```powershell
ssh-add "$HOME\Downloads\mykey.pem"
```
<img width="877" height="226" alt="Screenshot 2026-12-09 183517" src="https://github.com/user-attachments/assets/9b0b6d12-7516-43d5-9bf6-466550eb2cfc" />


Confirm the key is loaded:

```powershell
ssh-add -l
```

#### B. Connect to the bastion with agent forwarding

From PowerShell:

```powershell
ssh -A ec2-user@PUBLIC-EC2-PUBLIC-IP
```

For Ubuntu bastion hosts, use `ubuntu` as the username.

#### C. SSH to the private EC2

From the bastion host:

```bash
ssh ec2-user@10.0.2.10
```

For an Ubuntu private EC2:

```bash
ssh ubuntu@10.0.2.10
```

Replace the username and private IP with the values for your instance.

**Key requirement:** The private EC2 must trust the public key corresponding to the identity loaded in your local SSH agent. If the two instances were launched with different key pairs, load the key accepted by the private EC2 into the local agent before starting the forwarded SSH session.

Do not copy your PEM private key to the bastion host.

**Screenshot :** Terminal showing the SSH session from the bastion host to the private EC2. 

<img width="1021" height="923" alt="Screenshot 2026-12-09 183636" src="https://github.com/user-attachments/assets/539266e2-d4b5-472a-b4d9-095452b67f52" />
`.

## 10. Step 8 — Verify the private EC2 session

After connecting to the private EC2, run:

```bash
hostname
ip addr
```

To test SSH from the bastion host, exit the private instance:

```bash
exit
```

Then run:

```bash
ssh ec2-user@10.0.2.10
```

### Optional: Test ping

From the bastion host:

```bash
ping 10.0.2.10
```

Ping uses ICMP, not SSH. A failed ping does not prove that SSH is unavailable. To allow ping, configure an appropriate ICMP inbound rule on the private EC2 security group, sourced from the bastion host security group.

## 11. Troubleshooting

| Symptom | What to check |
|---|---|
| SSH connection timed out | Security groups, network ACLs, route tables, instance state, and SSH reachability |
| `Permission denied (publickey)` | Correct username, key identity, and `authorized_keys` on the target |
| `Connection refused` | SSH daemon status and host firewall |
| Ping fails but SSH works | ICMP may not be allowed; this is not necessarily an SSH problem |
| No route to host | VPC/subnet routing, network ACLs, and destination IP |
| Agent forwarding fails | Windows SSH agent, loaded key, `ssh -A`, and server/client forwarding settings |

Check the SSH service on the private instance:

Amazon Linux:

```bash
sudo systemctl status sshd
```

Ubuntu:

```bash
sudo systemctl status ssh
```

If necessary, start it:

Amazon Linux:

```bash
sudo systemctl start sshd
```

Ubuntu:

```bash
sudo systemctl start ssh
```

## 12. Final architecture and traffic flow

```text
Windows workstation
       |
       | SSH to public IPv4, TCP 22
       v
Public EC2 — Bastion Host
       |
       | SSH to private IPv4, TCP 22
       | VPC local route
       v
Private EC2
```

## 13. Interview questions

**Q1. How do you connect to a private EC2 instance?**  
Connect to a bastion host in a public subnet, then SSH to the private instance using its private IP address.

**Q2. Why is a NAT Gateway not required for this connection?**  
Both instances are in the same VPC. The VPC local route provides the route between their subnets.

**Q3. Does the private EC2 need a public IP?**  
No. The bastion host reaches it through its private IP address.

**Q4. What is a bastion host?**  
A hardened host that provides controlled administrative access to resources in private networks.

**Q5. Why use a security group ID as the source of the private EC2 SSH rule?**  
It permits traffic from network interfaces associated with the specified security group, avoiding dependence on a fixed source IP.

**Q6. What is the difference between an Internet Gateway and a NAT Gateway?**  
An Internet Gateway enables internet connectivity for appropriately addressed and routed resources. A NAT Gateway allows private-subnet resources to initiate outbound internet connections without needing public IP addresses.

## 14. Security best practices

1. Restrict bastion SSH access to trusted administrator IP addresses.
2. Permit private EC2 SSH only from the bastion security group.
3. Never store private SSH keys on the bastion host.
4. Use SSH agent forwarding only with trusted hosts.
5. Consider AWS Systems Manager Session Manager to avoid exposing inbound SSH.
6. Keep the bastion host patched and monitor administrative access.

## 15. Conclusion

In this lab, we configured SSH communication from a public EC2 instance to a private EC2 instance in the same VPC.

Key concepts covered:
- Public and private subnet routing.
- VPC local routes.
- Security group configuration.
- Bastion host access.
- SSH agent forwarding.
- Private IP connectivity.
- Basic troubleshooting.

**Key takeaway:** A private EC2 instance does not need a public IP address or NAT Gateway to accept SSH connections from a public EC2 instance in the same VPC. Correct routing and security rules are required.

---

**Lab:** Public EC2 to Private EC2 Connectivity  
**AWS services:** Amazon VPC, Amazon EC2, Internet Gateway, Route Tables, Security Groups  
**Protocol:** SSH over TCP 22  
**Status:** Completed after successful connectivity verification

