# AWS VPC and Networking Study Package

Package 15 in the DevOps study series. This package explains VPC design, IP addressing, subnets, routing, internet and NAT gateways, network security, endpoints, load balancers, DNS, hybrid connectivity, multi-VPC networking, monitoring, cost, and troubleshooting.

## Included files

- `AWS-VPC-and-Networking-Study-Notes.md` — detailed English notes
- `AWS-VPC-and-Networking-Study-Notes-Roman-Urdu.md` — Roman Urdu notes
- `AWS-VPC-Multi-AZ-Architecture-Poster.png` — resilient public, private, and data subnet topology
- `AWS-Network-Connectivity-and-Troubleshooting-Poster.png` — connectivity choices and packet-path diagnosis
- `AWS-VPC-and-Networking-Interview-MCQ-model-25-Questions.html` — interactive quiz with timer, shuffled questions and choices, scoring, and explanations

## Study sequence

1. Read the English or Roman Urdu notes.
2. Trace inbound and outbound packets on the multi-AZ poster.
3. Compare endpoint, peering, Transit Gateway, VPN, and Direct Connect choices.
4. Complete the safe read-only CLI lab.
5. Take the quiz and aim for at least 80%.

## Lab safety

- Use a learner account and confirm the active account and Region.
- Plan non-overlapping CIDRs before creating networks.
- Do not expose SSH or RDP to `0.0.0.0/0` or `::/0`.
- Remember that NAT gateways, public IPv4 addresses, endpoints, and data processing may incur cost.
- Delete lab resources in dependency order when finished.

Prepared for Muhammad Khalid Khan.
