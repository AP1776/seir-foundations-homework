# Week 7 Homework — VPC Networking and EC2 Lab

**Student:** Alex Petit  
**Course:** Balerica SEIR Foundations  
**AWS region:** `us-east-1` (N. Virginia)  
**VPC name:** `alex-petit-vpc`  
**Recorded VPC ID:** `vpc-03d1ad4a65b5e4477`  
**Repository directory:** `module1/lesson4_vpc/`

## 1. Overview

This Week 7 submission documents the required networking reading and quiz, a personalized VPC architecture, three public subnet/EC2 web-server labs across three Availability Zones, a Cisco Binary Game result, and 20 worked subnetting exercises. The evidence tables for **Section 8** are included **in this README**, following the folder organization required by the assignment.

All links below are **relative to this README**. Screenshot names match the exact `screenshots/` filenames in this repository, including capitalization and underscores. No WebP files are linked.

## 2. Main homework checklist

| Stage | Requirement | Status / evidence |
|---|---|---|
| 1 | Reading, videos, Section 27 quiz | Completed (student-reported); [Section 27 quiz screenshot](screenshots/Maarek_Section27_quiz.jpg) |
| 2 | Personalized network architecture | [network_architecture_AlexPetit.txt](network_architecture_AlexPetit.txt) |
| 3 | VPC plus three public subnets | Completed (student-reported); three public subnet web-page screenshots appear below; six checks reported passed |
| 4 | Three EC2 instances and lab notes | EC2 evidence in Sections 4 and 8; [lesson4_notes.md](lesson4_notes.md) |
| 5 | Cisco Binary Game | [Binary Game screenshot](screenshots/binary_game_high_score.jpg), 8,250 points, Level 4 |
| 6 | 20 subnetting problems with work and corrections | [subnetting_practice_AlexPetit.txt](subnetting_practice_AlexPetit.txt) |
| 7 | README and evidence tables | Both provided in this `README.md` (see Section 8) |
| 8 | Commit and push to GitHub | Completed, as reported by student; [repository folder](https://github.com/AP1776/seir-foundations-homework/tree/main/module1/lesson4_vpc) |
| 9 | Terminate EC2 instances and delete homework VPC | **Not independently verified**; confirm only after all necessary work and evidence are saved |

## 3. Personalized architecture plan

- **Logical VPC CIDR:** `10.190.0.0/16`, an RFC 1918 private IPv4 address range.
- **Planned public tier:** one `/24` subnet in each of three Availability Zones.
- **Planned private tiers:** one application-tier `/24` and one database-tier `/24` per Availability Zone. These are part of the design, **not proof of six deployed private subnets**.
- **Per `/24`:** `2^(32-24) = 256` addresses, of which `256 - 5 = 251` are normally AWS-assignable.

| Tier | `us-east-1a` | `us-east-1b` | `us-east-1c` |
|---|---|---|---|
| Public | `10.190.1.0/24` | `10.190.2.0/24` | `10.190.3.0/24` |
| Private 1 — application (planned) | `10.190.11.0/24` | `10.190.12.0/24` | `10.190.13.0/24` |
| Private 2 — database (planned) | `10.190.21.0/24` | `10.190.22.0/24` | `10.190.23.0/24` |

**Verification scope:** The public-instance private IPs and recorded subnet IDs are known from the lab. The exact AWS VPC/subnet CIDR settings were not independently verified from the available screenshot evidence; the CIDRs above represent the personalized address plan. See [network_architecture_AlexPetit.txt](network_architecture_AlexPetit.txt) for the topology, CIDR calculations, and routing/security considerations.

## 4. Recorded EC2 and public subnet inventory

The following data is a historical lab record, **not a claim that these instances are still running**.

| Resource | Public A | Public B | Public C |
|---|---|---|---|
| AZ | `us-east-1a` | `us-east-1b` | `us-east-1c` |
| EC2 name | `alex-petit-ec2-a` | `alex-petit-ec2-b` | `alex-petit-ec2-c` |
| EC2 ID | `i-0ffca3caae45a5acd` | `i-08c15d085df383c02` | `i-0693948b18ae2e3fe` |
| Subnet ID | `subnet-07c0aa1beab070bf0` | `subnet-08b6c61b0c885207e` | `subnet-0442b455b5125a3d3` |
| Private IP | `10.190.1.165` | `10.190.2.205` | `10.190.3.107` |
| Public IP at capture | `3.94.132.9` | `54.161.22.1` | `3.239.231.41` |
| Instance type | `t3.micro` | `t3.micro` | `t3.micro` |
| Software | Amazon Linux 2023 class AMI, Apache HTTP Server | Same | Same |
| Screenshot | [public_subnet_a.jpg](screenshots/public_subnet_a.jpg) | [public_subnet_b.jpg](screenshots/public_subnet_b.jpg) | [public_subnet_c.jpg](screenshots/public_subnet_c.jpg) |

All three public web pages were reached at the time evidence was captured. They displayed distinct private IPs/AZs and the common recorded VPC identifier. The live status of these historical EC2 resources is not asserted here.

## 5. Lab notes and observations

The [lesson4_notes.md](lesson4_notes.md) file contains the lab narrative and command/verification notes. Any optional BAM extra-credit work belongs in its own **BAM** section in that file. This main-homework README does not mark unfinished extra-credit tasks as complete.

## 6. Cisco Binary Game

The recorded Cisco Binary Game screenshot shows a **score of 8,250 at Level 4**.

[View binary_game_high_score.jpg](screenshots/binary_game_high_score.jpg)

## 7. Subnetting practice

The [subnetting_practice_AlexPetit.txt](subnetting_practice_AlexPetit.txt) file contains all **20 questions**, calculations, binary work, and corrections documented with `Fixed:` where applicable. The original attempts are preserved as required by the exercise.

## 8. Main homework evidence tables

### 8.1 Deliverables and required filenames

| Section / task | File or image | Evidence |
|---|---|---|
| Reading / Section 27 quiz | [Maarek_Section27_quiz.jpg](screenshots/Maarek_Section27_quiz.jpg) | Quiz screenshot |
| Section 4 architecture | [network_architecture_AlexPetit.txt](network_architecture_AlexPetit.txt) | VPC subnet design and calculations |
| Section 5 public subnet A | [public_subnet_a.jpg](screenshots/public_subnet_a.jpg) | Apache web page, AZ A |
| Section 5 public subnet B | [public_subnet_b.jpg](screenshots/public_subnet_b.jpg) | Apache web page, AZ B |
| Section 5 public subnet C | [public_subnet_c.jpg](screenshots/public_subnet_c.jpg) | Apache web page, AZ C |
| Section 5.5 lab notes | [lesson4_notes.md](lesson4_notes.md) | Narrative and troubleshooting notes |
| Binary Game | [binary_game_high_score.jpg](screenshots/binary_game_high_score.jpg) | Score 8,250; Level 4 |
| Section 7 subnetting | [subnetting_practice_AlexPetit.txt](subnetting_practice_AlexPetit.txt) | 20 completed questions and worked solutions |
| Section 8 evidence | This `README.md` | Consolidated evidence tables and linked screenshot gallery |

### 8.2 Screenshots (exact repo paths)

| Image path relative to `lesson4_vpc/` | Contents | Status |
|---|---|---|
| [`screenshots/Maarek_Section27_quiz.jpg`](screenshots/Maarek_Section27_quiz.jpg) | Section 27 quiz | File location confirmed by student |
| [`screenshots/binary_game_high_score.jpg`](screenshots/binary_game_high_score.jpg) | Cisco Binary Game result | File location confirmed by student |
| [`screenshots/public_subnet_a.jpg`](screenshots/public_subnet_a.jpg) | Public subnet A / Apache page | File location confirmed by student |
| [`screenshots/public_subnet_b.jpg`](screenshots/public_subnet_b.jpg) | Public subnet B / Apache page | File location confirmed by student |
| [`screenshots/public_subnet_c.jpg`](screenshots/public_subnet_c.jpg) | Public subnet C / Apache page | File location confirmed by student |

### 8.3 EC2 web-page evidence gallery

**Public subnet A — `us-east-1a`:**

![Apache web page in public subnet A](screenshots/public_subnet_a.jpg)

**Public subnet B — `us-east-1b`:**

![Apache web page in public subnet B](screenshots/public_subnet_b.jpg)

**Public subnet C — `us-east-1c`:**

![Apache web page in public subnet C](screenshots/public_subnet_c.jpg)

### 8.4 Reading and game evidence

**Section 27 quiz:**

![Maarek Section 27 quiz evidence](screenshots/Maarek_Section27_quiz.jpg)

**Cisco Binary Game:**

![Cisco Binary Game high-score evidence](screenshots/binary_game_high_score.jpg)

### 8.5 Evidence scope and checks

| Check | Evidence or limitation |
|---|---|
| Public subnet/EC2 pages in three AZs | Three public-subnet JPGs above |
| Three distinct private IPv4 addresses | `10.190.1.165`, `10.190.2.205`, `10.190.3.107` recorded during lab |
| Shared VPC identifier | `vpc-03d1ad4a65b5e4477` recorded from lab / displayed on pages |
| Three EC2 IDs and subnet IDs | Recorded lab inventory in Section 4 |
| Six VPC verification checks | Previously completed, student-reported; not individually shown by these five required screenshots |
| Subnetting calculations and original corrections | Complete in the Section 7 text file |
| AWS public subnet route tables / exact deployed CIDRs | Not independently proven by the linked screenshot set; design intent is not treated as deployed evidence |
| AWS cleanup | Confirm separately in AWS when no resources are needed |

## 9. Repository layout

```text
seir-foundations-homework/
└── module1/
    └── lesson4_vpc/
        ├── README.md
        ├── network_architecture_AlexPetit.txt
        ├── subnetting_practice_AlexPetit.txt
        ├── lesson4_notes.md
        └── screenshots/
            ├── Maarek_Section27_quiz.jpg
            ├── binary_game_high_score.jpg
            ├── public_subnet_a.jpg
            ├── public_subnet_b.jpg
            ├── public_subnet_c.jpg
            ├── BAM_7.1.jpg (optional)
            ├── BAM_7.2a.jpg (optional)
            ├── BAM_7.2b.jpg (optional)
            ├── BAM_7.3a.jpg (optional)
            ├── BAM_7.3b.jpg (optional)
            ├── BAM_7.4.jpg (optional)
            ├── BAM_7.5.jpg (optional)
            ├── BAM_7.6.jpg (optional)
            └── BAM_7.7.jpg (optional)
```

All five **main-homework** screenshot references above use the exact case-sensitive `.jpg` filenames. Section 8 evidence tables are embedded here rather than in a separate document.
