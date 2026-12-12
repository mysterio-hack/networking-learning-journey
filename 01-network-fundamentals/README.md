# 01 - Network Fundamentals

## Introduction

This section documents my understanding of fundamental computer networking concepts as part of my CCNA-level networking studies.

The objective is to understand how devices communicate, how data travels across networks, and the different models used to explain network communication.

## 1. OSI Model

### Overview

The Open Systems Interconnection (OSI) model is a conceptual framework that explains how data is transmitted between devices over a network.

It consists of seven layers, with each layer performing a specific function.

### The Seven Layers

| Layer | Name | Main Function |
|---|---|---|
| 7 | Application | Provides network services to applications. |
| 6 | Presentation | Handles data formatting, encryption and compression. |
| 5 | Session | Establishes, manages and terminates communication sessions. |
| 4 | Transport | Provides end-to-end data delivery and reliability. |
| 3 | Network | Handles logical addressing and routing. |
| 2 | Data Link | Handles framing and communication over a local link. |
| 1 | Physical | Transmits raw bits through physical transmission media. |

### Examples of Protocols and Technologies

- Application: HTTP, HTTPS, DNS, SMTP.
- Presentation: Data encoding, encryption and compression.
- Session: Session management.
- Transport: TCP and UDP.
- Network: IPv4, IPv6 and ICMP.
- Data Link: Ethernet and MAC addressing.
- Physical: Ethernet cabling, fibre optics and radio signals.

### Key Understanding

The OSI model helps explain how data moves through different networking layers. It also helps identify where network communication problems may occur.

## 2. TCP/IP Model

### Overview

The Transmission Control Protocol/Internet Protocol (TCP/IP) model describes the protocols and processes used to enable communication across interconnected networks, including the internet.

It commonly consists of four layers.

### The Four Layers

| Layer | Main Function | Examples |
|---|---|---|
| Application | Provides network communication services to applications. | HTTP, HTTPS, DNS, SMTP |
| Transport | Provides communication between devices and applications. | TCP, UDP |
| Internet | Handles logical addressing and packet routing. | IPv4, IPv6, ICMP |
| Network Access | Handles access to the physical network and transmission of data. | Ethernet, Wi-Fi |

### Key Understanding

The TCP/IP model is the practical networking model underlying internet communication. It groups networking functions into four layers.

## 3. Relationship Between OSI and TCP/IP

The OSI and TCP/IP models both explain network communication, but they organise networking functions differently.

| OSI Model | TCP/IP Model |
|---|---|
| Application | Application |
| Presentation | Application |
| Session | Application |
| Transport | Transport |
| Network | Internet |
| Data Link | Network Access |
| Physical | Network Access |

### Key Difference

- OSI uses seven layers and is mainly a reference model for understanding network communication.
- TCP/IP commonly uses four layers and describes the protocol architecture used for internet communication.

## 4. Practical Applications

Understanding these models helps with:

1. Network troubleshooting.
2. Understanding how data travels between devices.
3. Identifying networking protocols.
4. Understanding routers, switches and other networking devices.
5. Building a foundation for routing, switching and network security.

## 5. Learning Progress

| Topic | Status |
|---|---|
| OSI Model | Completed |
| TCP/IP Model | Completed |
| IPv4 Addressing | In Progress |
| Subnetting | Upcoming |

## 6. Learning Resources

- Jeremy's IT Lab - CCNA 200-301.
- Cisco Packet Tracer.
- Cisco Networking Academy.
