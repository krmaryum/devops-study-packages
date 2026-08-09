# IPv4 Subnetting Quiz and Study Notes

A practical learning package for students studying **IPv4 addressing, subnet masks, CIDR notation, subnet calculations, and VLSM**.

The package combines focused Markdown study notes with a 25-question interactive quiz. Several topics are available in both **English** and **Roman Urdu** to make difficult subnetting concepts easier to understand.

## Live Interactive Quiz

### [Launch the IPv4 Subnetting Quiz](https://khalidkhan.me/mcqs/networking/IPv4_Subnetting_Quiz.html)

## Package Contents

The package contains:

- One interactive HTML quiz
- 25 multiple-choice questions
- 25-minute countdown timer
- 80% passing score
- 12 focused Markdown study-note files
- English and Roman Urdu explanations
- Automatic answer checking and scoring
- Short explanation for every question
- Shuffled questions and answer choices on every reattempt

## Topics Covered

| Topic | What You Learn |
|---|---|
| IPv4 addressing | Structure and purpose of an IPv4 address |
| CIDR notation | Meaning of prefixes such as `/20`, `/24`, `/25`, `/26`, `/27`, and `/30` |
| Subnet masks | Converting CIDR prefixes into decimal subnet masks |
| Interesting octet | Identifying the octet used to calculate subnet boundaries |
| Block size | Calculating subnet increments with `256 - mask value` |
| Network ID | Finding the first address of a subnet |
| Broadcast address | Finding the last address of a subnet |
| Host range | Finding the first and last usable host addresses |
| Subnet splitting | Dividing larger networks into smaller subnets |
| Point-to-point links | Understanding traditional `/30` WAN subnets |
| VLSM | Assigning different subnet sizes according to host requirements |

## Study Notes

| Study Note | Language | Focus |
|---|---|---|
| [Interesting Octet and `/20` Study Notes](MCQS/Interesting_Octet_and_Slash_20_Subnetting_Study_Notes.md) | English | Interesting octet, subnet mask, and `/20` calculations |
| [Interesting Octet and `/20` Study Notes](MCQS/Interesting_Octet_and_Slash_20_Roman_Urdu_Study_Notes.md) | Roman Urdu | Beginner-friendly explanation of `/20` subnetting |
| [Broadcast Address of `10.0.0.0/24`](MCQS/Network-10.0.0.024-ka-Broadcast-Address-kya-hai.md) | English | Network and broadcast-address calculation |
| [Broadcast Address of `10.0.0.0/24`](MCQS/Network-10.0.0.024-ka-Broadcast-Address-kya-hai-Roman_Urdu.md) | Roman Urdu | Broadcast-address explanation in Roman Urdu |
| [Find the Subnet Containing `10.0.0.65/26`](MCQS/IP-address-%6010.0.0.6526%60%20kis-subnet-ka-hissa-hai.md) | Roman Urdu | Locating an IP address inside the correct subnet |
| [Convert `/25` to a Decimal Subnet Mask](MCQS/Prefix-%6025%60-ka-Subnet-Mask-decimal-form-mein-kya-hota-hai.md) | Roman Urdu | CIDR-to-mask conversion |
| [Find the Third Subnet Network ID](MCQS/Subnetting_3rd_Subnet_Network_ID_Notes.md) | English | Subnet ordering and network IDs |
| [Subnetting Block Size Study Notes](MCQS/Subnetting_Block_Size_Calculation_Study_Notes.md) | English | Block-size calculation and subnet increments |
| [Subnetting Block Size Study Notes](MCQS/Subnetting_Block_Size_Roman_Urdu.md) | Roman Urdu | Block-size calculation in Roman Urdu |
| [Point-to-Point WAN Link Subnetting](MCQS/Point_to_Point_WAN_Link_Subnetting_Notes.md) | English | Traditional `/30` WAN-link design |
| [VLSM Study Notes](MCQS/VLSM_Variable_Length_Subnet_Masking_English_Study_Notes.md) | English | Variable Length Subnet Masking |
| [VLSM Study Notes](MCQS/VLSM_Variable_Length_Subnet_Masking_Urdu_Study_Notes.md) | Roman Urdu | VLSM explained in Roman Urdu |

## Quiz Features

The interactive quiz includes:

- **25 questions** covering IPv4 addressing and subnetting
- **25-minute timer** with a warning during the final five minutes
- **Automatic submission** when the timer expires
- **Progress bar** and answered-question counter
- **Automatic scoring** with the number and percentage of correct answers
- **80% passing mark**
- **Correct and incorrect answer highlighting** after submission
- **Short explanations** for every question
- **Reattempt option** for additional practice
- **Independent shuffling** of both questions and answer choices on every attempt
- **Responsive dark design** for desktop, tablet, and mobile use

## Recommended Learning Path

1. Learn the structure of an IPv4 address and CIDR prefix.
2. Convert common CIDR prefixes into decimal subnet masks.
3. Identify the interesting octet.
4. Calculate the block size.
5. List subnet network IDs using the block-size increment.
6. Find each subnet's broadcast address.
7. Calculate the usable host range.
8. Study `/30` point-to-point links and VLSM.
9. Attempt the quiz without checking the notes.
10. Review every incorrect answer and reattempt the quiz.

## Quick Subnetting Reference

| Calculation | Formula or Method |
|---|---|
| Host bits | `32 - prefix length` |
| Total addresses | `2 ^ host bits` |
| Traditional usable hosts | `(2 ^ host bits) - 2` |
| Block size | `256 - interesting mask octet` |
| Next network | `current network + block size` |
| Broadcast address | `next network - 1` |
| First usable host | `network address + 1` |
| Last usable host | `broadcast address - 1` |

> **Note:** The traditional usable-host formula excludes the network and broadcast addresses. `/31` networks can be used on point-to-point links under RFC 3021, while `/32` identifies a single host route.

## Common CIDR Reference

| CIDR | Subnet Mask | Total Addresses | Traditional Usable Hosts |
|---:|---|---:|---:|
| `/20` | `255.255.240.0` | 4096 | 4094 |
| `/24` | `255.255.255.0` | 256 | 254 |
| `/25` | `255.255.255.128` | 128 | 126 |
| `/26` | `255.255.255.192` | 64 | 62 |
| `/27` | `255.255.255.224` | 32 | 30 |
| `/28` | `255.255.255.240` | 16 | 14 |
| `/29` | `255.255.255.248` | 8 | 6 |
| `/30` | `255.255.255.252` | 4 | 2 |

## Performance Guide

| Score | Result | Recommended Action |
|---:|---|---|
| 90–100% | Excellent | Continue to advanced VLSM and route summarization |
| 80–89% | Pass | Review any incorrect calculations |
| 60–79% | More practice needed | Revisit block size, network IDs, and broadcasts |
| Below 60% | Review the foundations | Study CIDR and subnet masks before reattempting |

## Run the Quiz Locally

1. Extract the downloaded package.
2. Open the `MCQS` directory.
3. Open `IPv4_Subnetting_Quiz.html` in a modern web browser.

On Linux, you may use:

```bash
xdg-open MCQS/IPv4_Subnetting_Quiz.html
```

No web server or installation is required for local use.

## Suggested Classroom Use

- Ask students to calculate each answer on paper before selecting an option.
- Require students to write the subnet mask, block size, network ID, broadcast address, and host range.
- Use the explanations to discuss mistakes after submission.
- Encourage reattempts until students consistently achieve at least 80%.
- Move from equal-size subnetting to VLSM after students understand subnet boundaries.

## Project Structure

```text
.
├── README.md
└── MCQS/
    ├── IPv4_Subnetting_Quiz.html
    ├── Interesting_Octet_and_Slash_20_Subnetting_Study_Notes.md
    ├── Interesting_Octet_and_Slash_20_Roman_Urdu_Study_Notes.md
    ├── Point_to_Point_WAN_Link_Subnetting_Notes.md
    ├── Subnetting_3rd_Subnet_Network_ID_Notes.md
    ├── Subnetting_Block_Size_Calculation_Study_Notes.md
    ├── Subnetting_Block_Size_Roman_Urdu.md
    ├── VLSM_Variable_Length_Subnet_Masking_English_Study_Notes.md
    ├── VLSM_Variable_Length_Subnet_Masking_Urdu_Study_Notes.md
    └── Additional focused subnetting notes
```

## Educational Purpose

This package is designed for networking students, Linux and DevOps learners, and anyone preparing for entry-level networking assessments. Practice the calculations manually first, then use the quiz to test speed and accuracy.

---

Created for practical IPv4 subnetting study and classroom revision.
