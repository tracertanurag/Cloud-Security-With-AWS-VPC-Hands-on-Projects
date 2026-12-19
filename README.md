# AWS VPC Setup 

## Overview

This repository contains hands-on AWS networking labs focused on understanding and implementing Amazon Virtual Private Cloud (VPC) networking.

The objective of this project is to understand how AWS resources communicate within a VPC, how public and private subnets work, and how to securely manage internet connectivity for EC2 instances.

The labs cover VPC creation, Internet Gateway configuration, Bastion Host connectivity, NAT Gateway implementation, and VPC Peering between two VPCs.

## Labs Covered

### 1. AWS VPC Setup and Internet Gateway Configuration

**Objective:** Create a custom VPC and configure internet connectivity using an Internet Gateway.

Topics covered:
- Creating a custom VPC.
- Configuring IPv4 CIDR blocks.
- Creating public  subnets.
- Creating and attaching an Internet Gateway.
- Configuring route tables.
- Associating subnets with route tables.
- Understanding public subnet connectivity.

[View Lab: VPC Setup and Internet Gateway Configuration](AWS-VPC-Setup-and-Internet-Gateway-Configuration/)

---

### 2. Connect Private EC2 from Public EC2 Using Bastion Host

**Objective:** Establish secure SSH connectivity to a private EC2 instance through a public EC2 instance acting as a Bastion Host.

Topics covered:
- Launching EC2 instances in public and private subnets.
- Configuring Security Groups.
- Understanding SSH connectivity.
- Connecting to a public EC2 instance.
- Accessing a private EC2 instance through a Bastion Host.
- Understanding SSH key authentication.
- Using SSH agent forwarding or secure key transfer approaches.

**Architecture:**

```text
             INTERNET
                 |
                 |
        Internet Gateway
                 |
          PUBLIC SUBNET
                 |
          Bastion Host
          (Public EC2)
                 |
                 | SSH
                 |
         PRIVATE SUBNET
                 |
           Private EC2
```

[View Lab: Connect Private EC2 Using Bastion Host](AWS%20VPC%20Lab%3A%20Connect%20Private%20EC2%20from%20Public%20EC2%20Using%20Bastion%20Host/)

---

### 3. Enable Internet Access for Private EC2 Using NAT Gateway

**Objective:** Configure outbound internet connectivity for a private EC2 instance using a NAT Gateway.

Topics covered:
- Creating a NAT Gateway in a public subnet.
- Allocating and associating an Elastic IP.
- Understanding NAT Gateway functionality.
- Configuring public and private route tables.
- Routing private subnet traffic through the NAT Gateway.
- Testing internet connectivity from a private EC2 instance.
- Understanding inbound and outbound traffic behavior.

**Architecture:**

```text
                 INTERNET
                     |
                     |
             Internet Gateway
                     |
                PUBLIC SUBNET
                     |
                NAT Gateway
                (Elastic IP)
                     |
                     |
               PRIVATE SUBNET
                     |
                 Private EC2
                     |
              Outbound Internet
```

**Important:** A NAT Gateway allows instances in private subnets to initiate outbound internet connections. It does not allow unsolicited inbound internet connections to those instances.

[View Lab: Enable Internet Access Using NAT Gateway](AWS%20VPC%3A%20Enable%20Internet%20Access%20for%20a%20Private%20EC2%20Using%20a%20NAT%20Gateway/)

---

### 4. VPC Peering: Connect Public EC2 to Private EC2 Across Two VPCs

**Objective:** Connect two VPCs with non-overlapping CIDR blocks using a VPC Peering Connection and securely SSH from a public EC2 instance in one VPC to a private EC2 instance in the other.

Topics covered:
- Creating two VPCs with non-overlapping CIDR blocks (`192.168.0.0/24` and `172.16.0.0/24`).
- Creating and auto-accepting a VPC Peering Connection.
- Updating route tables in both VPCs to route traffic through the peering connection.
- Launching a public EC2 instance and a private EC2 instance (no public IP) in separate VPCs.
- Using SSH agent forwarding (`ssh -A`) to hop between instances without copying private keys.
- Verifying private connectivity using private IP addresses.
- Understanding that VPC Peering is non-transitive.

**Architecture:**

```text
        INTERNET
            |
     Internet Gateway
            |
   VPC 1: 192.168.0.0/24
   PUBLIC SUBNET (192.168.0.0/28)
      Public EC2 (192.168.0.6)
            |
            |  VPC Peering Connection
            |  (private AWS network)
            |
   VPC 2: 172.16.0.0/24
   PRIVATE SUBNET (172.16.0.16/28)
      Private EC2 (172.16.0.27)
```

**Important:** Peering alone does not route traffic. Both VPC route tables need a route to the other VPC's CIDR through the peering connection, and Security Groups must allow the traffic.

[View Lab: VPC Peering - Public EC2 to Private EC2](AWS-VPC-Peering-Public-EC2-to-Private-EC2/)

---

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Creates an isolated virtual network |
| Public Subnet | Hosts internet-facing resources |
| Private Subnet | Hosts resources without direct public internet access |
| Internet Gateway | Enables internet connectivity for public subnet resources |
| NAT Gateway | Enables outbound internet access for private subnet resources |
| VPC Peering | Privately connects two VPCs over the AWS network |
| Amazon EC2 | Hosts virtual machines |
| Security Groups | Controls inbound and outbound instance traffic |
| Route Tables | Controls network traffic routing |
| Elastic IP | Provides a static public IPv4 address |
| SSH | Provides secure remote instance access |

## Key Concepts Learned

- VPC and subnet architecture.
- Public vs. private subnet.
- Internet Gateway vs. NAT Gateway.
- Route table configuration and subnet associations.
- Bastion Host architecture.
- SSH authentication and private key management.
- Security Group configuration.
- Private EC2 internet connectivity.
- Outbound vs. inbound traffic.
- VPC Peering and non-overlapping CIDR requirements.
- Non-transitive nature of VPC Peering.
- AWS network security fundamentals.

## Learning Objectives

After completing these labs, you should be able to:

1. Build a custom AWS VPC from scratch.
2. Configure public and private subnets.
3. Enable internet connectivity using an Internet Gateway.
4. Establish secure SSH communication between EC2 instances.
5. Access private EC2 instances using a Bastion Host.
6. Configure a NAT Gateway for private subnet internet access.
7. Connect two VPCs using VPC Peering and update route tables on both sides.
8. Troubleshoot basic AWS networking and connectivity issues.

## Important Security Practices

- Never expose SSH (port 22) to `0.0.0.0/0` unnecessarily.
- Restrict private EC2 SSH access to the Bastion Host security group.
- Never upload private SSH keys to GitHub.
- Blur or remove account IDs, ARNs and public IPs from screenshots before publishing.
- Keep application and database servers in private subnets whenever possible.
- Follow the principle of least privilege when configuring Security Groups.
- Delete unused NAT Gateways and release unused Elastic IPs to avoid unnecessary AWS charges.

## Repository Structure

```text
AWS-VPC-Setup-and-Internet-Gateway-Configuration/
│
├── AWS-VPC-Setup-and-Internet-Gateway-Configuration/
│   └── README.md
│
├── AWS VPC Lab: Connect Private EC2 from Public EC2 Using Bastion Host/
│   └── README.md
│
├── AWS VPC: Enable Internet Access for a Private EC2 Using a NAT Gateway/
│   └── README.md
│
├── AWS-VPC-Peering-Public-EC2-to-Private-EC2/
│   ├── README.md
│   └── screenshots/
│
├── .gitignore
└── README.md
```

## Hands-on Learning

All labs are performed using the AWS Management Console with practical configurations and connectivity testing.

Each lab includes step-by-step instructions, configuration details, architecture diagrams, and screenshots to demonstrate the implementation.

## Author

**Anurag**

AWS Cloud Security | Networking | IAM | Infrastructure Security

GitHub: https://github.com/tracertanurag

---

*This repository is part of my hands-on journey toward becoming an AWS Cloud Security Engineer.*
