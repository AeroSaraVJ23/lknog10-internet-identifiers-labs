![LKNOG Logo](../assets/lknog-logo.png)
# LKNOG10 – Managing and Securing Internet Identifiers

**Internet Identifiers Workshop | Lanka Network Operators Group (LKNOG10)**

This repository contains the learning materials, presentations, technical documentation, and hands-on laboratory exercises developed for the **Managing and Securing Internet Identifiers** workshop conducted as part of **LKNOG10**.

The workshop focuses on the management, operation, measurement, and security of critical Internet identifiers, including IP addresses, Autonomous System Numbers (ASNs), and the Domain Name System (DNS).

---

## Workshop Description

This workshop provides participants with a comprehensive understanding of the management, operation, and security of Internet identifiers such as IPv4 and IPv6 addresses, Autonomous System Numbers (ASNs), and the Domain Name System (DNS).

It aims to strengthen participants' technical knowledge and practical skills in managing Internet identifier resources securely, efficiently, and in accordance with globally recognised operational standards and best practices.

The workshop covers the fundamental concepts of Internet identifier management, allocation, registration, and operational practices, together with essential security technologies and mechanisms such as **DNS Security Extensions (DNSSEC), Internet Protocol Security (IPsec), and Resource Public Key Infrastructure (RPKI).**

Participants will explore how these technologies contribute to the security, stability, and resilience of Internet infrastructure by protecting DNS information, securing IP communications, and strengthening inter-domain routing security.

The programme combines technical presentations, interactive discussions, and hands-on laboratory sessions. Particular emphasis is placed on real-world operational scenarios, common security challenges, and practical approaches to improving Internet infrastructure resilience.

In addition, Internet measurement and monitoring aspects are explored, highlighting opportunities for research, innovation, open-source contributions, and regional technical collaboration.

## Topics Covered

The workshop covers the following key areas:

### 1. Internet Identifier Fundamentals
- Overview of Internet identifiers: IPv4, IPv6, ASNs, and DNS
- Internet governance and organisational functions
- Roles of ICANN, IANA, Regional Internet Registries (RIRs), and other relevant organisations
- Registry and Registrar functions
- Internet identifier allocation, registration, and management
- WHOIS and Registration Data Access Protocol (RDAP)

### 2. DNS Infrastructure and Operations
- Root Server System and its operation
- DNS architecture and hierarchy
- Recursive and authoritative DNS operations
- DNS record types and resolution processes
- Reverse DNS and its operational significance
- DNS troubleshooting and diagnostic tools

### 3. Securing Internet Identifiers
- Internet security fundamentals and operational best practices
- Internet Protocol Security (IPsec)
- Resource Public Key Infrastructure (RPKI)
- DNS Security Extensions (DNSSEC)
- Routing security and route origin validation
- Best Current Practice (BCP) frameworks
  - KINDNS
  - Mutually Agreed Norms for Routing Security (MANRS)

### 4. Universal Acceptance
- Universal Acceptance (UA) fundamentals
- Internationalised Domain Names (IDNs)
- Email Address Internationalisation (EAI)
- Inclusive and multilingual Internet accessibility

### 5. Internet Measurement and Operational Practices
- Internet measurement and monitoring
- Operational challenges in Internet infrastructure
- Network diagnostics and troubleshooting
- Research opportunities and open-source collaboration

## Target Audience

This workshop is intended for:

- Network engineers and network administrators
- DNS administrators and DNS operators
- Internet Service Provider (ISP) engineers and operators
- Network Operations Centre (NOC) personnel
- Cybersecurity professionals
- Internet infrastructure and routing specialists
- Technical staff from government and regulatory organisations
- University students, researchers, and professionals interested in Internet infrastructure

## Instructors

The workshop is delivered by experienced professionals and technical contributors representing organisations involved in Internet governance, network operations, research, and education.

| Initials | Instructor | Organisation |
|:---:|---|---|
| CW | **Champika Wijayatunga** | [ICANN](https://www.icann.org/) |
| TJ | **Tuwan Jaleel** | [LEARN](https://www.learn.ac.lk/) |
| SJ | **Sarani Jayasooriya** | [University of Peradeniya](https://www.ce.pdn.ac.lk/) |
| AA | **Anupam Agrawal** | [IIFON](https://iifon.net/) / [AIORI](https://aiori.in/) |
| AR | **Anand Raje** | [IIFON](https://iifon.net/) / [AIORI](https://aiori.in/) |

## Repository Structure

The repository is organised to provide easy access to workshop materials and practical exercises.

```text
lknog10-internet-identifiers-labs/
│
├── DNS/
│   ├── lab1-intro-to-dig.md
│   └── ...
│
├── RPKI/
│   └── ...
│
├── DNSSEC/
│   └── ...
│
├── IPsec/
│   └── ...
│
├── README.md
└── LICENSE
```

*Note: The directory structure will be updated as additional workshop materials and laboratory exercises are added.*

## Hands-on Laboratory Sessions

The practical component of the workshop is designed to help participants translate theoretical concepts into operational skills through guided exercises.

Each laboratory document aims to include:

- **Objective:** What participants will learn.
- **Prerequisites:** Required accounts, tools, and configurations.
- **Background:** Technical concepts relevant to the exercise.
- **Step-by-step Instructions:** Guided procedures for completing the lab.
- **Expected Results:** Outputs and observations participants should obtain.
- **Troubleshooting:** Common issues and recommended solutions.
- **Further Exploration:** Additional resources and opportunities for deeper learning.

Laboratory exercises will be published in their respective topic directories as they become available.

## Learning Outcomes

By the end of the workshop, participants should be able to:

1. Explain the Internet identifier ecosystem and the roles of relevant global organisations.
2. Understand IP address and ASN allocation, registration, and management processes.
3. Describe DNS architecture, hierarchy, and operational functions.
4. Perform basic DNS investigation and troubleshooting using appropriate tools.
5. Understand the principles and operational importance of DNSSEC, RPKI, and IPsec.
6. Identify common Internet infrastructure security challenges and apply relevant best practices.
7. Understand Universal Acceptance and its importance in an inclusive Internet.
8. Explore Internet measurement, research, and open-source collaboration opportunities.

## Learning Resources

The following resources provide additional technical documentation, learning materials, and practical exercises.

| Resource | Description |
|---|---|
| [APNIC Academy](https://academy.apnic.net/) | Technical training and Internet infrastructure learning resources |
| [APNIC Virtual Labs](https://academy.apnic.net/virtual-labs) | Hands-on virtual laboratory exercises, including RPKI-related learning |
| [ICANN](https://www.icann.org/) | Internet coordination, identifier management, and policy resources |
| [IANA](https://www.iana.org/) | Internet Assigned Numbers Authority functions and registries |
| [MANRS](https://manrs.org/) | Mutually Agreed Norms for Routing Security |
| [KINDNS](https://kindns.org/) | Knowledge-sharing initiative for DNS operational best practices |

## Contributions and Collaboration

This repository serves as a shared technical resource for workshop participants, instructors, and the wider Internet operations community.

Contributions, corrections, documentation improvements, and additional laboratory exercises are welcome.

If you identify an issue or would like to contribute:

1. Fork this repository.
2. Create a branch for your contribution.
3. Make the necessary changes or additions.
4. Submit a pull request with a clear description of your contribution.

We encourage participants to continue exploring, experimenting, documenting, and sharing their knowledge beyond the workshop.

## Acknowledgements

Special thanks to the instructors, supporting organisations, and the wider LKNOG community for contributing their expertise, experience, and resources towards strengthening technical capacity in Internet operations and security.

---

**Organised under:** Lanka Network Operators Group (LKNOG10)  
**Workshop:** Managing and Securing Internet Identifiers  
**Focus:** Internet Infrastructure | DNS | Routing Security | Internet Measurement | Operational Best Practices

*Building a more secure, stable, and resilient Internet through knowledge sharing and technical collaboration.*
