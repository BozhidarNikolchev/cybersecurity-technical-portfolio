TRYHACKME ROOM: WHAT IS NETWORKING?

==================================================
ROOM OVERVIEW
==================================================

This room introduces the fundamental concepts of computer networking and how devices communicate with each other.

Learning Objectives:

- Understand what a network is
- Learn why networks are important
- Understand how devices communicate
- Learn about IP addresses
- Understand public and private networks
- Become familiar with common networking devices
- Learn basic networking terminology

==================================================
WHAT IS A NETWORK?
==================================================

A network is a collection of devices connected together so they can communicate and share resources.

Examples of devices on a network:

- Computers
- Laptops
- Smartphones
- Servers
- Printers
- Routers
- Smart TVs

Examples of resources shared on a network:

- Files
- Internet access
- Printers
- Applications
- Databases

In simple terms, a network allows devices to talk to each other.

==================================================
WHY NETWORKING MATTERS
==================================================

Modern life depends on networks.

Examples:

- Sending emails
- Browsing websites
- Watching videos
- Online banking
- Cloud storage
- Online gaming
- Video conferencing

Without networking, computers would only function as isolated machines.

==================================================
TYPES OF NETWORKS
==================================================

LAN (Local Area Network)

A network that covers a small area.

Examples:

- Home networks
- Office networks
- School computer labs

Characteristics:

- Faster communication
- Limited geographic area
- Usually privately managed

Example:

A home router connecting:
- Laptop
- Smartphone
- Smart TV

==================================================
WAN (Wide Area Network)
==================================================

A network that spans large geographic areas.

Example:

The Internet

Characteristics:

- Connects many LANs together
- Covers cities, countries, and continents
- Uses infrastructure from Internet Service Providers (ISPs)

Examples:

- YouTube
- Microsoft 365
- Google
- Amazon

All rely on WAN connectivity.

==================================================
THE INTERNET
==================================================

The Internet is the world's largest WAN.

It consists of millions of connected devices and networks communicating with each other.

The Internet allows:

- Web browsing
- Email
- Cloud services
- Online communication
- Remote work

==================================================
IP ADDRESSES
==================================================

Every device on a network requires an address.

This address is called an IP Address.

Think of it like a postal address for a house.

Without an address, data would not know where to go.

Example IPv4 Address:

192.168.1.10

The IP address uniquely identifies a device on a network.

==================================================
PRIVATE IP ADDRESSES
==================================================

Private IP addresses are used inside local networks.

Examples:

192.168.x.x

10.x.x.x

172.16.x.x - 172.31.x.x

Private IP addresses:

- Are not directly accessible from the Internet
- Are commonly used in homes and businesses
- Help organize internal devices

Example:

Laptop:       192.168.1.10
Phone:        192.168.1.11
Printer:      192.168.1.12

==================================================
PUBLIC IP ADDRESSES
==================================================

Public IP addresses are used on the Internet.

Characteristics:

- Globally unique
- Assigned by Internet Service Providers (ISPs)
- Accessible from outside networks

Example:

A website server may have a public IP so users worldwide can access it.

==================================================
HOW DATA TRAVELS
==================================================

When you visit a website:

1. You type a URL
2. Your device finds the destination
3. Data is sent across multiple networks
4. The website responds
5. Your browser displays the page

This process usually takes only milliseconds.

==================================================
NETWORK DEVICES
==================================================

Router

Purpose:

Connects networks together.

Home routers typically connect:

- Home devices
- Internet provider

Responsibilities:

- Direct traffic
- Manage connections
- Assign IP addresses

==================================================
SWITCH
==================================================

Purpose:

Connect multiple devices within a local network.

Example:

An office switch may connect:

- Computers
- Printers
- Servers

Switches operate primarily inside LANs.

==================================================
SERVER
==================================================

A server provides services or resources to other devices.

Examples:

- Web servers
- File servers
- Database servers
- Email servers

Examples of services:

- Websites
- Online storage
- User authentication

==================================================
CLIENTS
==================================================

A client is a device that requests services.

Examples:

- Laptop
- Smartphone
- Tablet
- Desktop computer

Example:

Your web browser is a client.

A website server responds to the client's requests.

==================================================
PACKETS
==================================================

Data is transmitted across networks in small pieces called packets.

Instead of sending everything at once:

Large Data
↓

Small Packets
↓

Network Transmission
↓

Reassembled at Destination

Benefits:

- More efficient transmission
- Better error handling
- Reliable communication

==================================================
COMMON NETWORK PROTOCOLS
==================================================

Protocol

A set of rules for communication.

Devices must follow the same rules to communicate successfully.

==================================================
HTTP
==================================================

HyperText Transfer Protocol

Used for:

- Websites

Example:

http://example.com

==================================================
HTTPS
==================================================

HyperText Transfer Protocol Secure

Used for:

- Secure websites

Benefits:

- Encryption
- Privacy
- Protection against interception

Example:

https://example.com

Cybersecurity professionals frequently verify HTTPS usage during security assessments.

==================================================
DNS
==================================================

Domain Name System

Purpose:

Converts domain names into IP addresses.

Example:

www.tryhackme.com

↓

93.x.x.x

Humans remember names.

Computers communicate using IP addresses.

==================================================
CYBERSECURITY RELEVANCE
==================================================

Networking knowledge is one of the most important cybersecurity skills.

Used in:

- Vulnerability assessments
- Network monitoring
- Incident response
- Digital forensics
- Threat hunting
- Penetration testing

Common tools:

- Wireshark
- Nmap
- tcpdump
- Microsoft Defender
- Wazuh

Understanding networks helps security professionals understand how attackers move through systems and how defenders detect them.

==================================================
KEY TERMS
==================================================

Network
A group of connected devices.

LAN
Local Area Network.

WAN
Wide Area Network.

Internet
The world's largest WAN.

IP Address
A unique address assigned to a device.

Router
Connects networks together.

Switch
Connects devices within a network.

Server
Provides services or resources.

Client
Requests services.

Packet
A small unit of transmitted data.

Protocol
Rules used for communication.

DNS
Converts names into IP addresses.

HTTP
Protocol used for websites.

HTTPS
Encrypted version of HTTP.

==================================================
ROOM SUMMARY
==================================================

This room introduced the basic concepts of networking.

Key concepts learned:

1. Networks allow devices to communicate.
2. LANs connect devices locally.
3. WANs connect networks over large distances.
4. Every device requires an IP address.
5. Routers connect networks.
6. Switches connect local devices.
7. Data travels as packets.
8. Protocols define communication rules.
9. DNS translates names into IP addresses.
10. Networking knowledge is essential for cybersecurity.

Networking forms the foundation of almost every cybersecurity field, including blue team operations, penetration testing, digital forensics, incident response, cloud security, and network defense.

Author: Bozhidar Nikolchev
Course: TryHackMe - What is Networking?
Category: Networking Fundamentals
Status: Completed  



==================================================
PING
==================================================

Ping is a networking utility used to test whether a device can communicate with another device over a network.

Think of ping as sending a small message that asks:

"Are you there?"

If the destination device responds, the connection is working.

--------------------------------------------------
BASIC SYNTAX
--------------------------------------------------

Windows:

ping google.com

Linux:

ping google.com

--------------------------------------------------
EXAMPLE OUTPUT
--------------------------------------------------

Pinging google.com [142.250.74.14] with 32 bytes of data:

Reply from 142.250.74.14:
bytes=32 time=25ms TTL=117

Reply from 142.250.74.14:
bytes=32 time=23ms TTL=117

--------------------------------------------------
WHAT THE RESULTS MEAN
--------------------------------------------------

Reply From

The target device responded successfully.

Time

Shows how long it took to receive a response.

Example:

time=25ms

ms = milliseconds

Lower values generally mean a faster connection.

TTL

Time To Live

This value helps prevent packets from traveling forever through networks.

--------------------------------------------------
TESTING INTERNET CONNECTIVITY
--------------------------------------------------

You can use ping to determine whether your computer can reach another system.

Examples:

ping google.com

ping microsoft.com

ping tryhackme.com

If replies are received:

✓ Network communication is working

If requests time out:

✗ The destination may be unreachable
✗ There may be a network problem
✗ A firewall may be blocking responses

--------------------------------------------------
CHECKING DNS RESOLUTION
--------------------------------------------------

When you ping a website:

ping www.tryhackme.com

Your computer first contacts DNS to convert:

www.tryhackme.com

into an IP address such as:

104.x.x.x

If ping displays an IP address, DNS resolution is working.

Example:

Pinging www.tryhackme.com [104.x.x.x]

This means DNS successfully translated the domain name.

--------------------------------------------------
CYBERSECURITY RELEVANCE
--------------------------------------------------

Ping is frequently used by:

- Network Administrators
- Security Analysts
- SOC Analysts
- Incident Responders
- Penetration Testers

Common uses:

- Verify connectivity
- Troubleshoot network issues
- Identify reachable hosts
- Validate DNS functionality
- Test communication between systems

--------------------------------------------------
IMPORTANT LIMITATION
--------------------------------------------------

A failed ping does not always mean a system is offline.

Many organizations block ICMP traffic (the protocol used by ping) for security reasons.

Possible scenarios:

✓ System online, ping allowed
✓ System online, ping blocked
✗ System offline

Because of this, professionals often use tools such as:

- Nmap
- Wireshark
- traceroute
- tcpdump

for deeper network analysis.

--------------------------------------------------
QUICK LAB
--------------------------------------------------

Open Command Prompt and try:

ping 8.8.8.8

Google Public DNS Server

Then try:

ping google.com

Questions:

1. Did both respond?
2. Was an IP address displayed?
3. What was the average response time?
4. Was DNS working correctly?

This is often one of the first network troubleshooting tests performed in IT and cybersecurity.  