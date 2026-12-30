# Lesson 4 — VPC Networking Lab Notes

**Student:** Alex Petit  
**Course:** Balerica SEIR Foundations — Week 7  
**Region:** `us-east-1` (N. Virginia)  
**Repository location:** `module1/lesson4_vpc/`  
**Notes snapshot:** December 30, 2026

> **Evidence scope:** These notes reconstruct the lab results documented during the Week 7 work and the BAM_7.1 testing shared so far. They are not a direct export of an existing GitHub file or a live AWS-console inventory. Historical instance details do not imply that the resources are currently running. Items that still need a check are marked **Pending verification**.

## Section 5.5 — Public VPC / EC2 lab notes

### 1. Objective and architecture

Build a personalized VPC network, provide three public subnets across three Availability Zones, launch one EC2 web server in each public subnet, and verify that each website can be reached and displays the appropriate network metadata.

| Setting | Documented value |
|---|---|
| VPC name | `alex-petit-vpc` |
| Recorded VPC ID | `vpc-03d1ad4a65b5e4477` |
| Intended VPC CIDR | `10.190.0.0/16` |
| AWS region | `us-east-1` |
| Public subnet plan | `10.190.1.0/24`, `10.190.2.0/24`, `10.190.3.0/24` |
| AZ placement | `us-east-1a`, `us-east-1b`, `us-east-1c` |
| Private application subnet plan (not established as deployed) | `10.190.11.0/24`, `10.190.12.0/24`, `10.190.13.0/24` |
| Private database subnet plan (not established as deployed) | `10.190.21.0/24`, `10.190.22.0/24`, `10.190.23.0/24` |

The VPC and subnet CIDRs above represent the personalized architecture plan. The three public instance private addresses agree with those planned subnet ranges, but the exact CIDRs configured in AWS were not independently recorded from the console in the available evidence. The six private subnets are **proposed design entries**, not a claim that they were built during the three-instance main lab.

See [network_architecture_AlexPetit.txt](network_architecture_AlexPetit.txt) for the complete design and subnet calculations.

### 2. EC2 instance inventory

Recorded at the time of the main lab:

| Field | Instance A | Instance B | Instance C |
|---|---|---|---|
| Name | `alex-petit-ec2-a` | `alex-petit-ec2-b` | `alex-petit-ec2-c` |
| Instance ID | `i-0ffca3caae45a5acd` | `i-08c15d085df383c02` | `i-0693948b18ae2e3fe` |
| Instance type | `t3.micro` | `t3.micro` | `t3.micro` |
| Availability Zone | `us-east-1a` | `us-east-1b` | `us-east-1c` |
| Subnet ID | `subnet-07c0aa1beab070bf0` | `subnet-08b6c61b0c885207e` | `subnet-0442b455b5125a3d3` |
| Private IPv4 | `10.190.1.165` | `10.190.2.205` | `10.190.3.107` |
| Public IPv4 at capture | `3.94.132.9` | `54.161.22.1` | `3.239.231.41` |
| OS / image | Amazon Linux 2023 custom class AMI | Same | Same |
| HTTP service | Apache HTTP Server | Apache HTTP Server | Apache HTTP Server |

The EC2 IDs are recorded from the main lab; they are **not presented as the ID line from a BAM EC2-terminal screenshot**. The BAM_7.1 terminal runs were performed locally in VS Code Git Bash, not on EC2.

### 3. Build and validation observations

- The VPC and **three public subnets** were created as part of the main lab, one across each of the three listed Availability Zones.
- Six network-verification checks were reported as passed during the public-subnet build; the individual check commands and their exact output were not retained in the evidence available for this snapshot.
- Three `t3.micro` instances were launched from the class's Amazon Linux 2023 AMI, with user-data customization for Apache web pages.
- The three Apache pages were reached using the public IPv4 addresses recorded above. The pages displayed personalized content and the VPC identifier, private IPv4 address, and Availability Zone.
- At the time of the lab, the EC2 console showed the three instances running and each passing `3/3` status checks. This is a recorded observation, **not a live-state assertion**.

#### Main lab screenshots

| Evidence | Repository-relative file |
|---|---|
| Public subnet A / Apache page | [screenshots/public_subnet_a.jpg](screenshots/public_subnet_a.jpg) |
| Public subnet B / Apache page | [screenshots/public_subnet_b.jpg](screenshots/public_subnet_b.jpg) |
| Public subnet C / Apache page | [screenshots/public_subnet_c.jpg](screenshots/public_subnet_c.jpg) |
| Section 27 quiz | [screenshots/Maarek_Section27_quiz.jpg](screenshots/Maarek_Section27_quiz.jpg) |
| Cisco Binary Game (8,250 points, Level 4) | [screenshots/binary_game_high_score.jpg](screenshots/binary_game_high_score.jpg) |

The screenshot links use the instructor-specified filenames and are relative to this notes file in `module1/lesson4_vpc/`.

### 4. Troubleshooting and lessons learned

**Web-page text encoding:** One customized page displayed the Portuguese word *hambúrguer* with an incorrect accent. The HTML was corrected using the entity `&uacute;` for the accented `ú`. The page was retested and displayed the intended text.

**Networking observations:**

- A public subnet requires appropriate internet gateway routing, public addressing for the reachable instance, and security-group rules that permit the intended traffic. A subnet's name alone does not make it public.
- Within a VPC, the local route supports traffic between subnets, subject to security groups and network ACLs; a NAT gateway is not required for same-VPC communication.
- A `/24` provides `2^(32-24) = 256` total IPv4 addresses. AWS normally reserves five per subnet, leaving `256 - 5 = 251` assignable.
- A successful external HTTP check proves that the particular web endpoint was reachable at the time, but does not by itself establish every route-table or security-group setting.

### 5. Completion and cleanup status

- **Main lab:** Public VPC/subnet/EC2 work and the three web-page screenshots were reported complete.
- **GitHub submission:** The Week 7 files were reported committed and pushed to the repository.
- **AWS cleanup:** **Pending verification.** The conversation has not established that the historical EC2 instances were terminated or that the homework VPC was deleted. Confirm in AWS before marking teardown complete, and coordinate with BAM_7.4 if performing that extra credit.

---

## BAM — Optional extra credit (in progress)

Extra-credit work is documented separately so its unfinished steps are not confused with the completed main homework. The class requires extra-credit terminal screenshots to show time evidence, and browser screenshots to show the computer clock and date. Never expose AWS credentials, session tokens, Jira API tokens, or `.env` files.

### BAM_7.1 — Validate the VPC plan with Python

**Status:** **COMPLETE — all BAM_7.1 requirements confirmed** as of December 30, 2026. The screenshot was reviewed, Theo's example and the personalized plan both passed, the deliberate overlap produced the recorded failure, the original plan was restored and revalidated, and the written calculations and error are included below. The final restoration and local file placement were confirmed by the student; the final post-restoration terminal output was not separately supplied in the conversation.  
**Execution environment:** VS Code terminal, **Git Bash** (`MINGW64`) on the local Windows computer.  
**Screenshot evidence:** [screenshots/BAM_7.1.jpg](screenshots/BAM_7.1.jpg) — reviewed screenshot showing the personalized validation table, `PLAN OK`, terminal username/date, and the Windows clock/date. The student confirmed the submission files were saved locally.  
**EC2 instance ID from terminal screenshot:** Not applicable to this locally executed test; no EC2-terminal screenshot was supplied for BAM_7.1.

#### Plan checked

`check_my_vpc.py` was run against this nine-subnet **proposed** address plan:

| Tier | A | B | C |
|---|---|---|---|
| Public | `10.190.1.0/24` | `10.190.2.0/24` | `10.190.3.0/24` |
| Private 1 | `10.190.11.0/24` | `10.190.12.0/24` | `10.190.13.0/24` |
| Private 2 | `10.190.21.0/24` | `10.190.22.0/24` | `10.190.23.0/24` |

- VPC CIDR: `10.190.0.0/16`.
- The instructor's unchanged `10.20.0.0/16` example also returned `PLAN OK` in the earlier terminal output.
- On **December 30, 2026**, the personalized run displayed `3` public and `6` private subnets and `2,259` total AWS-assignable addresses.
- The personalized run ended with `PLAN OK — Chewbacca approves. RRRRAAAWWWRRR!`.
- The accepted screenshot displayed `whoami && date && python3 check_my_vpc.py`, the full subnet table and final `PLAN OK`, plus the Windows taskbar date and clock.

#### Two subnet calculations recorded for comparison

**Public subnet A — `10.190.1.0/24`:**

```text
Binary mask:       11111111.11111111.11111111.00000000
Dotted-decimal:    255.255.255.0
Host bits:         32 - 24 = 8
Total IPv4:        2^8 = 256
AWS-assignable:    256 - 5 = 251
Assignable range:  10.190.1.4 - 10.190.1.254
```

**Private 1 subnet B — `10.190.12.0/24`:**

```text
Binary mask:       11111111.11111111.11111111.00000000
Dotted-decimal:    255.255.255.0
Host bits:         32 - 24 = 8
Total IPv4:        2^8 = 256
AWS-assignable:    256 - 5 = 251
Assignable range:  10.190.12.4 - 10.190.12.254
```

**Did Python agree?** Yes. The terminal table showed a mask of `255.255.255.0`, 256 total addresses, 251 AWS-assignable addresses, and the expected ranges for both subnets. These calculations are documented here for comparison; the available evidence does not independently establish when the manual calculations were originally written.

#### Deliberate overlap test

I temporarily assigned `private1-b` the same CIDR as `private1-a` (`10.190.11.0/24`) and ran the validator. The terminal emitted this exact error line:

```text
  - private1-a 10.190.11.0/24 OVERLAPS private1-b 10.190.11.0/24
```

**Exact terminal output reconfirmed:** This `OVERLAPS` line is reproduced verbatim from the student's Git Bash `grep 'OVERLAPS' BAM_7.1_overlap_output.txt` output. Both names and both CIDRs match the reported failure, with no wording changed:

```text
  - private1-a 10.190.11.0/24 OVERLAPS private1-b 10.190.11.0/24
```

This correctly demonstrates detection of overlapping subnet ranges before a VPC deployment.

#### Restoration and final verification — Complete

The intentional change was temporary: `private1-b` was returned to **`10.190.12.0/24`**, while `private1-a` remained **`10.190.11.0/24`**. The student confirmed that the restoration, final `PLAN OK` validation, notes, and required JPG screenshot were all checked and saved. The final restored terminal output was not separately pasted into this conversation, so this confirmation is based on the student's reported verification rather than an independent inspection of the local terminal.

For reference, the final Git Bash verification commands are:

```bash
grep 'private1-b' check_my_vpc.py
whoami && date && python3 check_my_vpc.py
```

The correct plan should end with:

```text
Public: 3  Private: 6  Total AWS-usable: 2,259
PLAN OK — Chewbacca approves. RRRRAAAWWWRRR!
```

**BAM_7.1 checklist (complete):** Theo's unmodified plan tested; personalized plan passed; two hand-worked subnet masks and capacities compared with Python; deliberate overlap generated the exact error above; original plan restored and retested; timestamped JPG evidence reviewed; findings documented in this file. The optional `.bak` file and `BAM_7.1_overlap_output.txt` are not required submission files.

### Remaining optional BAM tasks (BAM_7.1 complete)

| Item | Current documented status | Required screenshot(s) |
|---|---|---|
| BAM_7.2 — Jira network backlog | Not yet documented as completed | `screenshots/BAM_7.2a.jpg`, `screenshots/BAM_7.2b.jpg` |
| BAM_7.3 — Reviewed change request | Not yet documented as completed | `screenshots/BAM_7.3a.jpg`, `screenshots/BAM_7.3b.jpg` |
| BAM_7.4 — Build private tiers and roll back | Not yet documented as completed | `screenshots/BAM_7.4.jpg` |
| BAM_7.5 — Scheduled teardown ticket | Not yet documented as completed | `screenshots/BAM_7.5.jpg` |
| BAM_7.6 — Jira tickets generated with Python | Not yet documented as completed | `screenshots/BAM_7.6.jpg` |
| BAM_7.7 — Next-lab runbook Steps 0–3 | Not yet documented as completed | `screenshots/BAM_7.7.jpg` |

The class's optional BAM work should be updated here only as each step is performed and evidence is recorded. Do not run the next lab's `create_balerica_vpc.sh` script as part of BAM_7.7; only syntax-check it in that task.

---

## References

- [Main Week 7 README and Section 8 evidence tables](README.md)
- [Personalized network architecture](network_architecture_AlexPetit.txt)
- [20-question subnetting practice](subnetting_practice_AlexPetit.txt)
