# Operating Systems: Introduction

## Platform

TryHackMe

## Module

Module 3 - Operating Systems Basics

## Overview

This room introduced operating systems and their role in modern computing. Operating systems act as the intermediary between hardware and software, allowing users and applications to interact with computer resources efficiently and safely.

The room explored the responsibilities of operating systems, different operating system types, the separation between kernel space and user space, and the two main methods of interacting with an operating system: graphical interfaces and command-line interfaces.

---

## Learning Objectives

- Understand what an operating system is.
- Understand the role an operating system plays.
- Explain the core duties of an operating system.
- Identify common operating system types.
- Understand the differences between kernel space and user space.
- Learn the differences between GUI and CLI interfaces.
- Practice gathering information from an operating system.

---

## What Is An Operating System?

An operating system (OS) is the core software that manages a computer's hardware, applications, and system resources.

Without an operating system, users and applications would need to communicate directly with hardware components.

Examples of operating systems include:

- Linux
- Windows
- macOS
- Android
- iOS

---

## Primary Responsibilities Of An Operating System

An operating system performs several important functions:

### Resource Management

The operating system manages:

- CPU usage
- RAM allocation
- Storage devices
- Network resources

This ensures applications can function without interfering with one another.

---

### Process Management

The operating system controls running programs and services.

Responsibilities include:

- Starting applications
- Stopping applications
- Scheduling CPU usage
- Managing background services

---

### File Management

The operating system organizes and manages files and directories.

Responsibilities include:

- Creating files
- Deleting files
- Storing data
- Managing permissions

---

### Security

Operating systems enforce security controls.

Examples:

- User accounts
- Password authentication
- Permissions
- Access controls

These mechanisms help protect systems and data from unauthorized access.

---

## Kernel Space

### Definition

Kernel space is the highly privileged area of the operating system where the kernel operates.

The kernel has direct access to hardware and system resources.

Responsibilities include:

- Memory management
- Device communication
- Process scheduling
- Hardware control

---

### Importance

The kernel is the core component of the operating system and is responsible for maintaining system stability and resource management.

---

## User Space

### Definition

User space is where normal applications run.

Applications in user space operate with limited permissions to protect system stability and security.

Examples:

- Web browsers
- Email clients
- Office applications
- Media players

---

### Security Benefit

Separating user space from kernel space helps prevent applications from directly accessing or damaging critical system resources.

---

## Common Operating System Types

### Desktop Operating Systems

Designed for personal computer use.

Examples:

- Windows
- Linux
- macOS

Used for:

- Productivity
- Development
- Gaming
- Everyday computing

---

### Mobile Operating Systems

Designed for smartphones and tablets.

Examples:

- Android
- iOS

Used for:

- Mobile applications
- Communication
- Web browsing

---

### Server Operating Systems

Designed to provide services to multiple users and systems.

Examples:

- Linux Server
- Windows Server

Used for:

- Websites
- Databases
- File sharing
- Cloud infrastructure

---

### Embedded Operating Systems

Designed for specialized hardware devices.

Examples:

- Smart TVs
- Routers
- Medical equipment
- IoT devices

These operating systems are optimized for specific tasks.

---

## Graphical User Interface (GUI)

### Definition

A GUI allows users to interact with a computer through visual elements.

Examples:

- Windows
- Icons
- Buttons
- Menus

---

### Advantages

- Easy to learn
- User-friendly
- Visual interaction

---

### Examples

- Windows Desktop
- Ubuntu Desktop
- Linux Mint
- macOS

---

## Command-Line Interface (CLI)

### Definition

A CLI allows users to interact with the operating system through typed commands.

Example:

```bash
ls
pwd
cd
```

---

### Advantages

- Faster for advanced users
- Greater control
- Powerful automation capabilities

---

### Examples

- Linux Terminal
- Windows PowerShell
- Command Prompt

---

## GUI vs CLI

### GUI

Advantages:

- Easier for beginners
- Visual navigation
- User-friendly

Disadvantages:

- May be slower for repetitive tasks
- Limited automation

---

### CLI

Advantages:

- Faster administration
- Better automation
- More precise control

Disadvantages:

- Steeper learning curve
- Requires command knowledge

---

## Practical Exercise

The room included hands-on interaction with an operating system to examine:

- System information
- User environment
- Operating system characteristics

The activity demonstrated how users can gather information directly from an operating system.

---

## Cybersecurity Relevance

Operating systems are one of the most important topics in cybersecurity.

Security professionals regularly interact with:

- Linux
- Windows
- macOS
- Cloud operating systems

Understanding operating systems supports:

### Offensive Security

- Enumeration
- Privilege escalation
- System discovery
- Exploitation research

### Defensive Security

- System hardening
- Security monitoring
- Incident response
- Log analysis

---

## Lessons Learned

- An operating system manages hardware and software resources.
- The kernel directly manages system resources.
- User space provides isolation for applications.
- Desktop, mobile, server, and embedded operating systems serve different purposes.
- GUIs provide visual interaction.
- CLIs provide powerful command-based interaction.
- Understanding operating systems is fundamental to cybersecurity.

---

## Reflection

This room introduced the operating system as the foundation of computing environments. By managing resources, processes, files, and security controls, the operating system enables applications and users to interact safely with hardware.

Understanding operating systems is essential because nearly every cybersecurity activity eventually involves interacting with, securing, investigating, or administering an operating system.

---

## Key Takeaways

- The operating system is the core software that manages computer resources.
- The kernel operates with direct access to hardware.
- User space isolates applications for security and stability.
- Operating systems exist in many forms, including desktop, mobile, server, and embedded systems.
- GUI and CLI are two primary methods of interacting with operating systems.
- Security professionals must understand operating systems to effectively secure and investigate systems.
- Operating systems form the foundation of modern cybersecurity.  