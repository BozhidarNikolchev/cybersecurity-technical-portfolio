# Client-Server Basics

## Platform

TryHackMe

## Module

Module 2 - Computer Fundamentals

## Overview

This room introduced the Client-Server model, which forms the foundation of how services are delivered across the internet. Devices communicate by sending requests and receiving responses, allowing users to access websites, applications, cloud services, and many other online resources.

A practical comparison was made using a pizza delivery scenario, where the client places an order and the server fulfills the request.

The room also explored HTTP communication and demonstrated how requests and responses are exchanged behind the scenes when visiting a website.

---

## Learning Objectives

- Understand the Client-Server model.
- Understand the concepts of:
  - DNS
  - Client
  - Server
  - Port
  - Protocol
  - Network

---

## Key Concepts

### Client-Server Model

The Client-Server model is a communication structure where one device requests a service and another device provides it.

Example:

```text
Client
   ↓ Request
Server
   ↓ Response
Client
```

A simple analogy is ordering a pizza:

```text
Customer (Client)
        ↓ Order
Pizza Shop (Server)
        ↓ Pizza
Customer (Client)
```

The client initiates communication and the server responds with the requested information or service.

---

### Client

A client is a device or application that requests information from another system.

Examples:

- Web browsers
- Mobile applications
- Email clients
- Desktop applications

Client devices commonly include:

- Laptops
- Smartphones
- Tablets
- Desktop computers

---

### Server

A server is a computer that provides services, resources, or information to clients.

Examples:

- Web servers
- File servers
- Mail servers
- Database servers

Servers are designed to handle requests from multiple clients and provide services continuously.

---

### DNS (Domain Name System)

DNS translates domain names into IP addresses.

Example:

```text
tryhackme.com
        ↓
IP Address
```

Without DNS, users would need to remember numerical IP addresses instead of easy-to-read website names.

---

### Port

Ports identify specific services running on a computer.

Examples:

```text
80   - HTTP
443  - HTTPS
22   - SSH
53   - DNS
```

Ports allow multiple services to operate simultaneously on the same device.

---

### Protocol

A protocol is a set of rules that systems follow when exchanging information.

Examples include:

- HTTP
- HTTPS
- DNS
- SSH
- SMTP

Protocols ensure that devices can communicate and understand one another.

---

### Network

A network is a collection of connected devices that can communicate and share resources.

Examples:

- Home networks
- School networks
- Corporate networks
- The Internet

Networks enable communication between clients and servers across local and global environments.

---

## HTTP Communication

The room demonstrated how websites operate using the HTTP protocol.

Example workflow:

```text
Web Browser
       ↓ HTTP Request
Web Server
       ↓ HTTP Response
Web Browser
```

When a user visits a website:

1. The client sends a request.
2. The server processes the request.
3. The server returns a response.
4. The client displays the received content.

This communication occurs every time a webpage is loaded.

---

## Practical Exercise

A practical example was used to examine how client requests and server responses operate behind the scenes.

The exercise demonstrated how websites serve information using the HTTP protocol and reinforced the concepts of clients, servers, protocols, and networking.

---

## Cybersecurity Relevance

Understanding the Client-Server model is essential because most cybersecurity activities involve network communication.

Examples include:

### Offensive Security

- Reconnaissance
- Service discovery
- Port scanning
- Web application testing

### Defensive Security

- Network monitoring
- Traffic analysis
- Firewall management
- Security investigations

A strong understanding of client-server communication provides a foundation for future networking and cybersecurity topics.

---

## Lessons Learned

- The Client-Server model powers most internet services.
- Clients initiate communication by sending requests.
- Servers respond by providing information or services.
- DNS translates domain names into IP addresses.
- Ports identify specific services on a system.
- Protocols define communication rules.
- HTTP enables website communication between browsers and servers.

---

## Reflection

This room demonstrated how devices communicate across networks and how services are delivered over the internet. Understanding clients, servers, DNS, ports, protocols, and HTTP communication provides a foundation for future study in networking, Linux, web technologies, and cybersecurity.

The pizza ordering analogy helped illustrate the client-server relationship in a simple and memorable way.

---

## Key Takeaways

- The Client-Server model is the foundation of internet communication.
- Clients request services; servers provide them.
- DNS translates human-readable names into IP addresses.
- Ports identify services running on systems.
- Protocols define communication standards.
- HTTP enables web communication through requests and responses.
- Understanding these concepts is essential for cybersecurity and networking.  