# Week 7 — Evidence Tables and Lab Verification

**Student:** Alex Petit  
**Course:** Balerica SEIR Foundations  
**Lab:** Week 7 — VPC networking, EC2, binary practice, and subnetting  
**Region:** `us-east-1`  
**VPC:** `alex-petit-vpc` (`vpc-03d1ad4a65b5e4477`)  
**Back to:** [README.md](README.md)

## 1. Evidence status legend

| Status | Interpretation |
|---|---|
| **Screenshot-confirmed** | The item is visible in a saved image collected during the lab. |
| **Student-reported** | The work was reported completed but independent screenshots are not present here. |
| **Design / proposed** | A planned network address or behavior, **not** a verified deployed resource. |
| **Pending** | Work or evidence not yet completed at the time of preparing this file. |

## 2. Homework evidence tracker

| Stage | Deliverable | Status | Evidence / note |
|---:|---|---|---|
| 1 | Required reading, videos, Section 27 quiz | Student-reported complete | No quiz/reading screenshot in this package |
| 2 | Personalized network architecture | File prepared | [network_architecture_AlexPetit.txt](network_architecture_AlexPetit.txt) |
| 3 | VPC plus three public subnets | Student-reported complete | Six network checks reported passed; subnet IDs appear in EC2 inventory |
| 4 | Three EC2 instances, web pages, lab notes | Screenshot-confirmed at capture | [Console](screenshots/ec2-instances-list.jpg) · [A](screenshots/instance-a.jpg) · [B](screenshots/instance-b.jpg) · [C](screenshots/instance-c.jpg) |
| 5 | Cisco Binary Game | Screenshot-confirmed | [Game screenshot](screenshots/cisco-binary-game.jpg) — 8,250 points, Level 4 |
| 6 | Twenty subnetting exercises | Written file complete | [subnetting_practice_AlexPetit.txt](subnetting_practice_AlexPetit.txt) |
| 7 | README and evidence tables | Prepared | [README.md](README.md) and this document |
| 8 | Git commit and push | Student-reported complete | [GitHub homework repository](https://github.com/AP1776/seir-foundations-homework/tree/main/module1/lesson4_vpc); latest commit not independently inspected |
| 9 | Terminate instances / clean up VPC | Pending | Complete only after evidence and submission are secure |

## 3. EC2 instance and subnet inventory

These identifiers and addresses were recorded from the Week 7 lab. **Public IP addresses, status checks, and service reachability are historical observations, not current-state assertions.**

| Property | Instance A | Instance B | Instance C |
|---|---|---|---|
| EC2 name | `alex-petit-ec2-a` | `alex-petit-ec2-b` | `alex-petit-ec2-c` |
| Instance ID | `i-0ffca3caae45a5acd` | `i-08c15d085df383c02` | `i-0693948b18ae2e3fe` |
| VPC ID | `vpc-03d1ad4a65b5e4477` | Same | Same |
| Availability Zone | `us-east-1a` | `us-east-1b` | `us-east-1c` |
| Subnet ID | `subnet-07c0aa1beab070bf0` | `subnet-08b6c61b0c885207e` | `subnet-0442b455b5125a3d3` |
| Private IPv4 | `10.190.1.165` | `10.190.2.205` | `10.190.3.107` |
| Public IPv4 at capture | `3.94.132.9` | `54.161.22.1` | `3.239.231.41` |
| Instance type | `t3.micro` | `t3.micro` | `t3.micro` |
| OS / AMI description | Balerica Amazon Linux 2023 class AMI | Same | Same |
| HTTP server | Apache (`httpd`) | Apache (`httpd`) | Apache (`httpd`) |
| Status at capture | Running; 3/3 checks passed | Running; 3/3 checks passed | Running; 3/3 checks passed |
| HTTP page screenshot | [A](screenshots/instance-a.jpg) | [B](screenshots/instance-b.jpg) | [C](screenshots/instance-c.jpg) |

## 4. Planned subnet and address table

The proposed `/24` boundaries below match the observed EC2 private addresses and the class's numbering convention. **The saved screenshots do not independently verify the actual AWS VPC or subnet CIDR settings.**

| Tier | Zone | Proposed CIDR | 256 total / 251 AWS-assignable per /24 | Deployment evidence |
|---|---|---|---|---|
| Public | `us-east-1a` | `10.190.1.0/24` | Yes | EC2-A is in subnet ID `subnet-07c0aa1beab070bf0`, private IP `10.190.1.165`; CIDR assumed |
| Public | `us-east-1b` | `10.190.2.0/24` | Yes | EC2-B is in subnet ID `subnet-08b6c61b0c885207e`, private IP `10.190.2.205`; CIDR assumed |
| Public | `us-east-1c` | `10.190.3.0/24` | Yes | EC2-C is in subnet ID `subnet-0442b455b5125a3d3`, private IP `10.190.3.107`; CIDR assumed |
| App private (proposed) | `us-east-1a` | `10.190.11.0/24` | Yes | Design only; not shown as created |
| App private (proposed) | `us-east-1b` | `10.190.12.0/24` | Yes | Design only; not shown as created |
| App private (proposed) | `us-east-1c` | `10.190.13.0/24` | Yes | Design only; not shown as created |
| DB private (proposed) | `us-east-1a` | `10.190.21.0/24` | Yes | Design only; not shown as created |
| DB private (proposed) | `us-east-1b` | `10.190.22.0/24` | Yes | Design only; not shown as created |
| DB private (proposed) | `us-east-1c` | `10.190.23.0/24` | Yes | Design only; not shown as created |

**CIDR calculation:** `/24` leaves `32 - 24 = 8` host bits; `2^8 = 256` total; AWS reserves five, so `256 - 5 = 251` assignable IPv4 addresses. The nine planned `/24` blocks do not overlap each other. Their presence in a design does not confirm actual deployment.

## 5. Screenshot evidence catalog

| Evidence ID | Path | Screenshot content | Supports | Does **not** establish |
|---|---|---|---|---|
| E-01 | [EC2 console listing](screenshots/ec2-instances-list.jpg) | Three EC2 rows, captured instance attributes and health indicators | Instance deployment and historical status | Current instance status or VPC route-table details |
| E-02 | [Instance A page](screenshots/instance-a.jpg) | Apache page with `10.190.1.165`, `us-east-1a` and VPC ID | HTTP webpage content in AZ A | Exact subnet CIDR or security-group rules |
| E-03 | [Instance B page](screenshots/instance-b.jpg) | Apache page with `10.190.2.205`, `us-east-1b` and VPC ID | HTTP webpage content in AZ B | Exact subnet CIDR or security-group rules |
| E-04 | [Instance C page](screenshots/instance-c.jpg) | Apache page with dinner photograph, `10.190.3.107`, `us-east-1c` and VPC ID | Customized HTTP webpage in AZ C | Exact subnet CIDR or current server availability |
| E-05 | [Cisco Binary Game](screenshots/cisco-binary-game.jpg) | Game Over screen, score 8,250, Level 4 | Game completion screenshot | A course scoring threshold not provided in evidence |

### E-01 — EC2 console

![EC2 instances console](screenshots/ec2-instances-list.jpg)

### E-02 — EC2-A, us-east-1a

![EC2 instance A HTTP page](screenshots/instance-a.jpg)

### E-03 — EC2-B, us-east-1b

![EC2 instance B HTTP page](screenshots/instance-b.jpg)

### E-04 — EC2-C, us-east-1c

![EC2 instance C HTTP page](screenshots/instance-c.jpg)

### E-05 — Cisco Binary Game

![Cisco Binary Game score 8250 level 4](screenshots/cisco-binary-game.jpg)

## 6. Validation notes

| Check | Observed or reported outcome | Evidence category |
|---|---|---|
| All three EC2 instances appear in the console listing | Yes, at time of capture | Screenshot-confirmed |
| Three distinct Availability Zones | `us-east-1a`, `us-east-1b`, `us-east-1c` | Screenshot-confirmed from page metadata / inventory |
| Three distinct private IPs | `10.190.1.165`, `10.190.2.205`, `10.190.3.107` | Screenshot-confirmed |
| Common VPC identifier across page metadata | `vpc-03d1ad4a65b5e4477` | Screenshot-confirmed |
| Apache pages loaded over HTTP | Yes, at capture | Screenshot-confirmed |
| Three EC2 instance health checks | 3/3 passed for each at capture | Screenshot-confirmed / lab notes |
| Six VPC verification checks | All six passed, as reported by student | Student-reported; standalone check screenshots not present |
| Cisco Binary Game score | 8,250; Level 4 | Screenshot-confirmed |
| 20 subnetting problems and work | 20 entries with calculations and corrections | Written file present |
| Exact VPC and public-subnet CIDR values | Not established by current screenshots | Verify from AWS if required |
| IGW, route table, security group and NACL details | Not established by current screenshots | Not claimed as verified |
| GitHub push | Completed, per student confirmation | Student-reported; remote not independently inspected |
| Resource termination and VPC cleanup | Not yet evidenced | Pending |

## 7. File and submission checklist

- [x] `README.md` prepared
- [x] `evidence_tables.md` prepared
- [x] `network_architecture_AlexPetit.txt` included
- [x] `subnetting_practice_AlexPetit.txt` included
- [x] EC2 console screenshot included
- [x] Three EC2 web-page screenshots included
- [x] Cisco Binary Game screenshot included
- [ ] Confirm exact VPC/subnet CIDRs in AWS if the class requires deployed CIDR evidence
- [x] Commit and push to GitHub (student-reported; verify updated screenshot links after pushing these corrections)
- [ ] Confirm all evidence is safely saved and no later exercise requires the resources
- [ ] Terminate EC2 instances and remove lab-only VPC resources when appropriate

**Important:** The evidence here is a historical record. Resource cleanup is intentionally not marked as done, and no live AWS changes are performed by this documentation.
