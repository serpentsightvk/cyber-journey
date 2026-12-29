# Write-ups

Technical notes and lab write-ups from my cybersecurity learning journey, started 27 Dec 2026. Each one is written in my own words after doing the work myself. I publish one new write-up a week.

Part of the [cyber-journey](../README.md) repository.

## Scope and ethics

- I test only systems I own and labs that explicitly allow it: OverTheWire, TryHackMe, PortSwigger Web Security Academy, picoCTF, and my own virtual machines.
- I never publish passwords, flags or level-by-level walkthroughs. These write-ups explain concepts, methods and mistakes.
- Nothing here is advice for production systems.

## Index

| # | Write-up | Topic | Status |
|---|---|---|---|
| – | [Linux basics from Bandit](linux-basics-from-bandit.md) | Linux command line | Published |
| – | [Glossary](glossary.md) | Core security terms | In progress |
| 1 | How Linux file permissions work, with examples I tested | Linux | Planned |
| 2 | Ten questions, answered with grep, awk, sort and uniq | Linux, text processing | Planned |
| 3 | Key-based SSH setup, and why keys beat passwords | Linux, SSH | Planned |
| 4 | What I check first on an unfamiliar Linux server | Linux administration | Planned |
| 5 | One HTTP request, dissected layer by layer | Networking, Wireshark | Planned |
| 6 | Subnetting by hand: the method and five worked examples | Networking | Planned |
| 7 | The TCP handshake, DNS and DHCP as seen in Wireshark | Networking, Wireshark | Planned |
| 8 | What the TLS handshake protects, and what it doesn't | Networking, TLS | Planned |
| 9 | Ten Wireshark display filters I actually use | Networking, Wireshark | Planned |
| 10 | My port scanner versus Nmap | Python, scanning | Planned |
| 11 | Hashing, encryption and encoding: the differences | Cryptography | Planned |
| 12 | Reading SSH logs: what a brute-force attempt looks like | Logs, detection | Planned |
| 13–14 | Building a pcap analyzer in Python | Python, networking | Planned |

I update this table whenever a write-up is published.

## How each write-up is structured

1. **Goal:** what I set out to learn or build.
2. **Environment:** the tools, versions and lab I used.
3. **Steps:** the commands and the reasoning behind each one.
4. **What went wrong:** mistakes, dead ends and how I fixed them.
5. **What I learned:** the concept in my own words.
6. **Defence:** how the issue is prevented or detected.
7. **References:** the sources I relied on.

## Conventions

- File names: `NN-short-title.md`, for example `01-file-permissions.md`.
- Screenshots go in an `images/` folder with descriptive names, and never show personal information.
- Every command in a write-up was run by me, and the output shown is real.
