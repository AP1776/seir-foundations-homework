# Week 7 Homework — VPC Networking and EC2 Lab

**Student:** Alex Petit  
**Course:** Balerica SEIR Foundations  
**AWS Region:** `us-east-1` (US East — N. Virginia)  
**VPC Name:** `alex-petit-vpc`  
**VPC ID:** `vpc-03d1ad4a65b5e4477`  
**Evidence capture:** December 2026; the Stage 4 EC2 evidence was documented on December 5, 2026.

## Overview

This Week 7 lab covers IPv4 CIDR notation and RFC 1918 addressing, an AWS VPC with public subnets in three Availability Zones, three EC2 web servers, a Cisco Binary Game exercise, and twenty subnetting questions with calculations. This repository folder collects the network design, screenshots, lab observations, and written exercises.

The EC2 and subnet IDs below were recorded during the lab. **IP addresses and instance state describe the time of capture, not current AWS resources.** The specific VPC and subnet CIDR blocks shown in the address *plan* are based on the class numbering convention and observed EC2 private addresses; the actual AWS CIDR settings were not independently captured in the available screenshots.

## Homework checklist

| Stage | Task | Documentation status | Evidence |
|---:|---|---|---|
| 1 | Reading, videos, and Section 27 quiz | Completed, student-reported | Course activity; no separate screenshot in this package |
| 2 | Personalized network architecture | Document prepared | [Network architecture](network_architecture_AlexPetit.txt) |
| 3 | Build VPC and three public subnets | Completed, student-reported; six networking checks passed | VPC/subnet IDs and EC2 associations in the inventory below |
| 4 | Launch three EC2 instances, screenshots, and notes | Completed and documented | [Evidence tables](evidence_tables.md#ec2-instance-and-subnet-inventory) and [EC2 console screenshot](screenshots/ec2-instances-list.webp) |
| 5 | Cisco Binary Game and screenshot | Completed; score **8,250**, level **4** | [Binary Game screenshot](screenshots/cisco-binary-game.webp) |
| 6 | Twenty subnetting questions with work shown | All 20 reviewed and documented | [Subnetting practice](subnetting_practice_AlexPetit.txt) |
| 7 | README and evidence tables | **Prepared in this package** | `README.md` and `evidence_tables.md` |
| 8 | Commit and push to GitHub | Pending — do not claim completed before pushing | Add repository URL or commit after push |
| 9 | Terminate EC2 instances and clean up lab VPC | Pending — do only after submission evidence is preserved | Verify resource deletion in AWS after cleanup |

## Architecture and address plan

The lab uses three public web-server instances distributed across `us-east-1a`, `us-east-1b`, and `us-east-1c`. Each instance ran Apache HTTP Server on an Amazon Linux 2023 custom class AMI, with a page displaying its private IP address, Availability Zone, and common VPC ID.

**Proposed/personalized address plan — not independently console-verified:**

| Availability Zone | Public subnet CIDR in plan | Application tier (proposed only) | Database tier (proposed only) |
|---|---|---|---|
| `us-east-1a` | `10.190.1.0/24` | `10.190.11.0/24` | `10.190.21.0/24` |
| `us-east-1b` | `10.190.2.0/24` | `10.190.12.0/24` | `10.190.22.0/24` |
| `us-east-1c` | `10.190.3.0/24` | `10.190.13.0/24` | `10.190.23.0/24` |

The illustrative VPC CIDR is `10.190.0.0/16`. The **public** subnets were built for this exercise; the **private application/database** entries are an architectural extension, **not evidence of deployed private subnets or databases**. Confirm actual VPC/subnet CIDR values against AWS before representing the plan as the deployed configuration.

```text
                          Internet (HTTP)
                                 |
                      Internet gateway (design)
                                 |
              +-------------------------------------+
              | alex-petit-vpc                      |
              | vpc-03d1ad4a65b5e4477             |
              | Proposed CIDR: 10.190.0.0/16        |
              |                                     |
              | us-east-1a  us-east-1b  us-east-1c  |
              |   Public A    Public B    Public C  |
              |   EC2-A       EC2-B       EC2-C     |
              | 10.190.1.165 10.190.2.205 10.190.3.107|
              +-------------------------------------+
```

Internet gateway and route-table details are **design intent** in this diagram; their IDs and route associations were not included in the reviewed screenshots. For the full rationale, CIDR math, routing model, and security considerations, see [network_architecture_AlexPetit.txt](network_architecture_AlexPetit.txt).

## EC2 instance inventory

| EC2 name | Availability Zone | Instance ID | Subnet ID | Private IP | Public IP at capture |
|---|---|---|---|---|---|
| `alex-petit-ec2-a` | `us-east-1a` | `i-0ffca3caae45a5acd` | `subnet-07c0aa1beab070bf0` | `10.190.1.165` | `3.94.132.9` |
| `alex-petit-ec2-b` | `us-east-1b` | `i-08c15d085df383c02` | `subnet-08b6c61b0c885207e` | `10.190.2.205` | `54.161.22.1` |
| `alex-petit-ec2-c` | `us-east-1c` | `i-0693948b18ae2e3fe` | `subnet-0442b455b5125a3d3` | `10.190.3.107` | `3.239.231.41` |

All three instances used `t3.micro`. At the time of the recorded EC2 console screenshot, they appeared **Running** and passed **3/3 status checks**. Their custom HTTP pages were accessible at the time screenshots were taken. The public addresses may subsequently have changed, and the instances may no longer be running.

## EC2 web evidence

| Screenshot | Captured evidence |
|---|---|
| [Instances list](screenshots/ec2-instances-list.webp) | Three EC2 rows, identifiers, placement, and captured status checks |
| [Instance A](screenshots/instance-a.webp) | Apache page; private IP `10.190.1.165`, AZ `us-east-1a`, VPC ID |
| [Instance B](screenshots/instance-b.webp) | Apache page; private IP `10.190.2.205`, AZ `us-east-1b`, VPC ID |
| [Instance C](screenshots/instance-c.webp) | Customized Apache page with dinner photograph; private IP `10.190.3.107`, AZ `us-east-1c`, VPC ID |

![EC2 A web page](screenshots/instance-a.webp)

For all four screenshots, descriptions, and evidence limitations, see [evidence_tables.md](evidence_tables.md).

## Cisco Binary Game

A screenshot records **Game Over**, **score 8,250**, and **Level 4**. The score is documented by the image; no separate claim about a required minimum score is made.

![Cisco Binary Game — score 8250, level 4](screenshots/cisco-binary-game.webp)

## Subnetting practice

The [subnetting practice file](subnetting_practice_AlexPetit.txt) contains 20 completed exercises on binary conversion, private IPv4 ranges, CIDR masks, AWS subnet reservations, subnet alignment, overlapping networks, and VPC route selection. Each question includes work. Where revisions were needed, original attempts and `Fixed:` explanations are retained. The calculations were worked through manually without a subnet calculator.

## Evidence index

| File | Purpose |
|---|---|
| [`network_architecture_AlexPetit.txt`](network_architecture_AlexPetit.txt) | Personalized design, EC2 network data, CIDR calculations, architecture and routing notes |
| [`subnetting_practice_AlexPetit.txt`](subnetting_practice_AlexPetit.txt) | All 20 subnetting questions with calculations and corrections |
| [`evidence_tables.md`](evidence_tables.md) | Detailed inventories, source-to-claim mapping, screenshot references, and verification notes |
| [`screenshots/ec2-instances-list.webp`](screenshots/ec2-instances-list.webp) | EC2 console view |
| [`screenshots/instance-a.webp`](screenshots/instance-a.webp) | HTTP evidence for AZ A |
| [`screenshots/instance-b.webp`](screenshots/instance-b.webp) | HTTP evidence for AZ B |
| [`screenshots/instance-c.webp`](screenshots/instance-c.webp) | HTTP evidence for AZ C |
| [`screenshots/cisco-binary-game.webp`](screenshots/cisco-binary-game.webp) | Cisco Binary Game score and level |

## Verification scope and remaining actions

**Verified by screenshots:** distinct EC2 private IPs and Availability Zones, common VPC ID displayed on the three web pages, the EC2 console instance listing and captured status checks, and the Cisco game score/level.

**Reported by the student, not independently shown in the packaged screenshots:** completion of reading/quiz and all six VPC networking checks.

**Architecture plan, not verified deployed CIDRs:** `10.190.0.0/16`, the three public `/24` CIDRs, and six proposed private `/24` networks. Confirm from the VPC and Subnets consoles if the homework requires the exact deployed ranges.

**Still to complete:** commit and push the submission folder to GitHub; verify it is visible in the repository; only then terminate the homework EC2 instances and clean up the lab VPC and dependent resources when no longer needed for another exercise. Do not delete live resources merely because they appear in this README.

---

**Submission note:** This README and the accompanying evidence tables are formatted for GitHub Markdown. The original Week 7 homework page was not available for an exact line-by-line rubric comparison, so this submission does not claim verification of unobserved AWS configuration or class-specific requirements.
