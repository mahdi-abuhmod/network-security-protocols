# Network Security Protocols

This repository contains my coursework for ENCS5322 (Network Security Protocols) at Birzeit University.

## ESP Echo Protocol — IETF draft analysis

For this assignment, I explored the IETF IPSECME working group and reviewed version 05 of the ESP Echo Protocol Internet-Draft. I wanted to understand why ESP traffic can fail even when IKEv2 negotiation succeeds, and how the proposed echo mechanism helps troubleshoot IPsec connectivity.

The report covers:

- The role of the IPSECME working group.
- ESP Echo requests and replies, Security Associations (SAs), and the Reply Path SPI.
- A mailing-list discussion about SPI validation and the risk of reflection and amplification attacks.
- Connections to the IKEv2 and ESP concepts covered in class.
- The relevant IETF 127 meeting agenda.

[Read my original assignment report (PDF)](docs/IPsec-ESP-Echo-Protocol-Analysis.pdf)

This is a technical analysis of a draft, not an implementation or a penetration-testing project.
