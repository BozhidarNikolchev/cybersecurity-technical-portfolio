# Operating System Security

## Platform

TryHackMe

## Module

Module 03 - Operating Systems Basics

## Room Overview

This room introduced fundamental operating system security concepts and demonstrated SSH authentication on Linux systems.

Operating system security involves protecting the operating system from unauthorized access, malware, misuse, and other threats that could compromise confidentiality, integrity, or availability.

---

## What Is Operating System Security?

Operating system security is the collection of mechanisms used to protect an operating system and the resources it manages.

Security controls help ensure that:

- Authorized users can access resources.
- Unauthorized users are prevented from gaining access.
- Data remains accurate and trustworthy.
- Systems remain available and functional.

---

## The CIA Triad

### Confidentiality

Protecting information from unauthorized access.

Examples:

- Passwords
- Encryption
- Access controls

### Integrity

Ensuring data cannot be modified without authorization.

Examples:

- File permissions
- Hashing
- Digital signatures

### Availability

Ensuring systems and services are accessible when needed.

Examples:

- System backups
- Redundancy
- Disaster recovery plans

---

## Authentication

Authentication is the process of verifying identity.

Examples:

- Username and password
- SSH keys
- Smart cards
- Biometrics

Authentication answers:

"Who are you?"

---

## Authorization

Authorization determines what an authenticated user is allowed to do.

Examples:

- Read files
- Modify files
- Execute programs
- Access administrative functions

Authorization answers:

"What are you allowed to do?"

---

## Principle of Least Privilege

Users should only receive the permissions necessary to perform their tasks.

Benefits:

- Reduces attack surface
- Limits damage from compromised accounts
- Improves accountability

Example:

A standard employee account should not have administrator privileges.

---

## Accounts and Permissions

Operating systems use accounts and permissions to control access.

Examples:

- User accounts
- Administrator accounts
- Root account (Linux)

Permissions determine who can:

- Read
- Write
- Execute

specific files and resources.

---

## Password Security

Strong passwords should:

- Be unique
- Be difficult to guess
- Contain a mix of character types
- Avoid personal information

Weak passwords increase the risk of unauthorized access and credential attacks.

---

## Updates and Patching

Operating systems receive security updates to correct vulnerabilities.

Reasons to patch:

- Fix security flaws
- Prevent exploitation
- Improve stability
- Reduce attack surface

Unpatched systems are common attack targets.

---

## Malware Protection

Common threats include:

- Viruses
- Worms
- Ransomware
- Trojans
- Spyware

Security software and safe user behavior help reduce risk.

---

## SSH (Secure Shell)

SSH is a secure protocol used for remote access to Linux systems.

Default Port:

22

SSH provides:

- Encrypted communication
- Secure authentication
- Remote administration

Unlike Telnet, SSH encrypts transmitted data.

---

## SSH Authentication

SSH allows a user to authenticate to a remote machine.

Basic syntax:

ssh username@ip_address

Example:

ssh analyst@10.10.10.10

Components:

username = account being used

@ = separator

ip_address = target host

---

## Why SSH Is Important

Security professionals frequently use SSH to:

- Manage Linux servers
- Configure systems
- Investigate incidents
- Transfer files securely
- Perform administration remotely

SSH is one of the most commonly used remote management protocols in cybersecurity.

---

## Linux Root Account

Linux contains a privileged account called:

root

The root account has unrestricted control over the system.

Because of its power, access to root privileges should be carefully controlled.

---

## Security Best Practices

- Use strong passwords.
- Keep operating systems updated.
- Remove unnecessary software.
- Apply least privilege.
- Use secure authentication methods.
- Monitor user activity.
- Limit administrative access.
- Use SSH instead of insecure remote protocols.

---

## Key Terms

Confidentiality
Protect information from unauthorized access.

Integrity
Protect information from unauthorized modification.

Availability
Ensure systems remain operational.

Authentication
Verify identity.

Authorization
Determine permitted actions.

Least Privilege
Grant only required permissions.

SSH
Secure remote access protocol.

Root
Highest privileged Linux account.

---

## Commands Learned

ssh username@ip_address

Example:

ssh user@10.10.10.10

---

## What I Learned

- Operating systems require security controls.
- Authentication verifies identity.
- Authorization controls access.
- Strong passwords are essential.
- Updates help prevent exploitation.
- Least privilege reduces security risks.
- SSH provides secure remote access to Linux systems.
- Root accounts require careful management.

---

## Cybersecurity Relevance

Operating system security forms the foundation of system administration, incident response, threat hunting, digital forensics, and security operations.

Understanding authentication, authorization, least privilege, and SSH is essential before studying advanced topics such as system hardening, privilege escalation, identity management, and access control.

---

## Summary

This room introduced the basic principles of operating system security, including authentication, authorization, permissions, least privilege, patching, malware protection, and secure remote access using SSH. SSH is a critical tool for securely managing Linux systems and is widely used throughout cybersecurity and system administration.  