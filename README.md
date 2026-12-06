# EWB AWS VPC Peering Mini Project

**Student Name:** Karthik Balaji R  
**Course:** AWS DevOps Internship — EWB Courses  
**Project Track:** EWB CLOUD LABS Student Project Workbook — AWS VPC Peering  
**Target AWS Region:** `ap-south-1` (Asia Pacific - Mumbai)  
**Platform:** Amazon Web Services (AWS)  
**Status:** Local Documentation & Scripts Validated / AWS Deployment & Live Testing `PENDING` (Awaiting AWS Access & Cost Approval)  

---

## 1. Project Overview

This project designs and documents a secure dual-VPC architecture on AWS interconnected using **VPC Peering** *(live AWS deployment and verification are currently `PENDING`)*. The architecture models an enterprise multi-VPC design pattern where a public perimeter Bastion host in one VPC manages access to private workloads in isolated subnets across two VPCs without exposing backend instances to the public internet.

### Key Architectural Highlights
- **VPC A (`10.10.0.0/16`)**: Contains a public subnet hosting an SSH Bastion host (`10.10.1.10`) with an attached Internet Gateway (`ewb-igw-a`), and a private subnet hosting Application instance A (`10.10.2.10`).
- **VPC B (`10.20.0.0/16`)**: Private VPC with **no direct Internet Gateway** and **no NAT Gateway**, hosting Application instance B (`10.20.1.10`) and communicating privately with VPC A over peering.
- **VPC Peering Connection (`ewb-a-b-peer`)**: Non-transitive Layer 3 private IPv4 interconnect between VPC A and VPC B.
- **Bastion Access Pattern**: Secure administrative access into both private workloads (`ewb-app-a` and `ewb-app-b`) using SSH ProxyJump originating from the operator's laptop via the Bastion.
- **Least Privilege Security**: Strict `/32` host-based firewall rules on Security Groups forbidding any `0.0.0.0/0` exposure to private instances.

---

## 2. Repository Directory Structure

```text
KARTHIK BALAJI - EWB MINI PROJECT/
│
├── .gitignore                        # Excludes .pem keys, AWS credentials, logs, OS junk
├── README.md                         # Main project documentation & landing page
├── PROJECT-AUDIT.md                  # Full technical audit findings & corrective actions
├── FINAL-EWB-COMPLIANCE-AUDIT.md     # Strict official EWB assignment compliance audit
├── FINAL-COMPLETION-CHECKLIST.md     # Deliverable status tracker (COMPLETED/PENDING/BLOCKED)
├── PROJECT-PLAN.md                   # Phased implementation roadmap & verification milestones
├── ARCHITECTURE.md                   # Comprehensive architectural design & cost estimates
├── AWS-RESOURCE-INVENTORY.md         # Live inventory ledger for AWS Resource IDs, IPs, AMIs
├── SECURITY-GROUPS.md                # Security group rules matrix and CIDR rationale (/32 isolation)
├── ROUTING.md                        # Route tables, longest-prefix matching, forward/return flows
├── TESTING.md                        # Verification test matrix (Baseline, Peering, SSH, Failure)
├── TROUBLESHOOTING.md                # Diagnostic decision trees for SSH, Routing, and ICMP issues
├── VIVA-QUESTIONS.md                 # 20 architectural and networking exam/interview questions
├── CLEANUP.md                        # Safe teardown sequence and cost-avoidance checklist
│
├── architecture/
│   ├── architecture-diagram.md       # ASCII & Mermaid network topology diagrams
│   └── architecture-diagram.drawio   # Standard Draw.io XML network architecture diagram
│
├── aws/                              # Detailed step-by-step console implementation guides
│   ├── 01-vpc-a.md                   # Phase 1-5: VPC A, Subnets, IGW, Route Tables
│   ├── 02-vpc-b.md                   # Phase 6: VPC B, Private Subnet, Route Table
│   ├── 03-security-groups.md         # Phase 7: Security groups definition & ingress rules
│   ├── 04-ec2.md                     # Phase 8-10: Key pair, EC2 provisioning, ProxyJump
│   ├── 05-baseline-test.md           # Phase 11: Pre-peering baseline failure test
│   ├── 06-vpc-peering.md             # Phase 12: VPC peering request, acceptance, active state
│   ├── 07-routes.md                  # Phase 13: Updating routing tables with peering routes
│   ├── 08-ssh-ping-validation.md     # Phase 14-15: Bidirectional ICMP & SSH ProxyJump validation
│   ├── 09-controlled-failure.md      # Phase 16: Security group rule removal & recovery validation
│   └── 10-cleanup.md                 # Phase 17: Systematic infrastructure decommissioning
│
├── scripts/
│   ├── README.md                     # Usage instructions (Linux EC2 & Windows PowerShell)
│   ├── verify-network.sh             # Linux script for IP/MTU/route checks & ICMP ping test
│   ├── collect-network-info.sh       # Linux script to collect OS, network & IMDSv2 audit info
│   └── workstation-check.ps1         # Windows PowerShell helper for IP, SSH & AWS CLI checks
│
├── evidence/                         # Placeholder folders for AWS Console & CLI screenshots
│   ├── 01-vpc-a/
│   ├── 02-vpc-b/
│   ├── 03-security-groups/
│   ├── 04-ec2/
│   ├── 05-baseline/
│   ├── 06-peering/
│   ├── 07-routes/
│   ├── 08-validation/
│   ├── 09-controlled-failure/
│   └── 10-cleanup/
│
└── report/
    ├── REPORT.md                     # Formal 23-section academic submission report
    ├── REPORT.pdf                    # Formatted PDF export of the academic report
    └── screenshot-index.md           # Ledger mapping evidence screenshots to test cases
```

### Quick Documentation Navigation
- **Design & Planning**: [PROJECT-PLAN.md](PROJECT-PLAN.md) · [ARCHITECTURE.md](ARCHITECTURE.md) · [architecture-diagram.md](architecture/architecture-diagram.md) · [SECURITY-GROUPS.md](SECURITY-GROUPS.md) · [ROUTING.md](ROUTING.md)
- **Implementation Guides**: [01-vpc-a.md](aws/01-vpc-a.md) -> [02-vpc-b.md](aws/02-vpc-b.md) -> [03-security-groups.md](aws/03-security-groups.md) -> [04-ec2.md](aws/04-ec2.md) -> [05-baseline-test.md](aws/05-baseline-test.md) -> [06-vpc-peering.md](aws/06-vpc-peering.md) -> [07-routes.md](aws/07-routes.md) -> [08-ssh-ping-validation.md](aws/08-ssh-ping-validation.md) -> [09-controlled-failure.md](aws/09-controlled-failure.md) -> [10-cleanup.md](aws/10-cleanup.md)
- **Verification & Audit**: [AWS-RESOURCE-INVENTORY.md](AWS-RESOURCE-INVENTORY.md) · [TESTING.md](TESTING.md) · [TROUBLESHOOTING.md](TROUBLESHOOTING.md) · [PROJECT-AUDIT.md](PROJECT-AUDIT.md) · [FINAL-EWB-COMPLIANCE-AUDIT.md](FINAL-EWB-COMPLIANCE-AUDIT.md) · [FINAL-COMPLETION-CHECKLIST.md](FINAL-COMPLETION-CHECKLIST.md)
- **Scripts, Report & Cleanup**: [scripts/README.md](scripts/README.md) · [report/REPORT.md](report/REPORT.md) · [report/screenshot-index.md](report/screenshot-index.md) · [VIVA-QUESTIONS.md](VIVA-QUESTIONS.md) · [CLEANUP.md](CLEANUP.md)

---

## 3. Architecture Summary

| Component | Resource Name | CIDR / IP | Subnet Type | Association |
| :--- | :--- | :--- | :--- | :--- |
| **VPC A** | `ewb-vpc-a` | `10.10.0.0/16` | Multi-tier | Region: `ap-south-1` |
| Subnet A1 | `ewb-a-public` | `10.10.1.0/24` | Public | Route to `ewb-igw-a` |
| Subnet A2 | `ewb-a-private` | `10.10.2.0/24` | Private | Isolated / Peering only |
| Internet Gateway | `ewb-igw-a` | N/A | Internet attachment | Attached to `ewb-vpc-a` |
| **VPC B** | `ewb-vpc-b` | `10.20.0.0/16` | Private VPC (No IGW / No NAT) | Region: `ap-south-1` |
| Subnet B1 | `ewb-b-private` | `10.20.1.0/24` | Private | No IGW / Peering only |
| **Peering** | `ewb-a-b-peer` | `10.10.0.0/16 <-> 10.20.0.0/16` | Inter-VPC | Requester: VPC A, Accepter: VPC B |
| **EC2 Bastion** | `ewb-bastion` | `10.10.1.10` (Public IP Auto-assigned) | Public | In `ewb-a-public`, SG: `ewb-sg-bastion` |
| **EC2 App A** | `ewb-app-a` | `10.10.2.10` (No Public IP) | Private | In `ewb-a-private`, SG: `ewb-sg-app-a` |
| **EC2 App B** | `ewb-app-b` | `10.20.1.10` (No Public IP) | Private | In `ewb-b-private`, SG: `ewb-sg-app-b` |

---

## 4. Universal Tags

All AWS resources created as part of this mini-project must be tagged with:
- `Project`: `EWB-VPC-Peering`
- `Student`: `Karthik Balaji R`
- `Environment`: `Lab`

---

## 5. Security & Safety Guidelines

1. **Zero Credential Exposure**: No AWS Access Keys, Secret Keys, or SSH private keys (`.pem` / `.id_rsa`) are stored inside this project repository.
2. **Strict Host Isolation**: Inbound SSH to private instances is restricted strictly to the Bastion private IP (`10.10.1.10/32`). No private instance has a public IPv4 address or an Internet Gateway route.
3. **No Unrestricted Inbound CIDRs**: Inbound `0.0.0.0/0` is strictly forbidden across all security groups. The Bastion SSH port (`22`) is scoped exclusively to the student's current laptop public IP (`<STUDENT_PUBLIC_IP>/32`). (Default outbound `0.0.0.0/0` rules are documented in [SECURITY-GROUPS.md](SECURITY-GROUPS.md)).
4. **Evidence-Driven**: No test or resource state is marked complete without capturing the required AWS Console screenshot or CLI terminal log in the [evidence/](evidence/) directory.
5. **Cost Control**: `t3.micro` instances and Public IPv4 addresses are potentially billable depending on account Free Tier/credit status (see [ARCHITECTURE.md](ARCHITECTURE.md)). Always obtain confirmation before launch and execute [CLEANUP.md](CLEANUP.md) once evidence is saved.
