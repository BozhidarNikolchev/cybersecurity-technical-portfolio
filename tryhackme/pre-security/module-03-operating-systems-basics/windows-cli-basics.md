# Windows CLI Basics

## Room

TryHackMe - Windows CLI Basics

## Objective

Learn how to use the Windows Command Prompt (CMD) to navigate the filesystem, locate files, read file contents, and gather basic system and network information.

## Command Prompt (CMD)

A text-based interface used to interact with Windows through commands instead of the graphical user interface (GUI).

## Core Commands

Current directory:

cd

List files and folders:

dir

Change directory:

cd FolderName

Move up one directory:

cd ..

Move to drive root:

cd \

Switch drives:

D:

## Hidden Files

Show all files, including hidden and system files:

dir /a

Show only hidden files:

dir /a:h

### What Is an Attribute?

An attribute is metadata that describes a file or folder.

Examples:

H = Hidden
R = Read-only
S = System
A = Archive

A hidden file is not necessarily secret. The hidden attribute simply affects visibility.

## Finding Files

Search for a file recursively through all subdirectories:

dir /s filename

Example:

dir /s notes.txt

Meaning:

Search the current directory and all subdirectories for notes.txt.

Locate executable files:

where notepad.exe

## Reading File Contents

Display file contents:

type filename.txt

Example:

type notes.txt

## System Information

Display detailed system information:

systeminfo

Useful information includes:

- Operating System
- Hostname
- Installed RAM
- Processor Information
- System Type
- Uptime

## System Type

System Type shows CPU architecture.

Examples:

x86 = 32-bit

x64 = 64-bit

Why it matters:

- Determines which software can run
- Affects malware compatibility
- Affects exploit development
- Helps identify system capabilities

## Network Information

Basic network configuration:

ipconfig

Detailed network configuration:

ipconfig /all

Useful information:

- IP Address
- MAC Address
- Default Gateway
- DNS Servers
- DHCP Information

## Enumeration Commands

Display current user:

whoami

Display computer name:

hostname

Display operating system information:

systeminfo

Display network information:

ipconfig

Display detailed network information:

ipconfig /all

## Linux vs Windows

Current Directory

Linux:
pwd

Windows:
cd

List Files

Linux:
ls

Windows:
dir

Show Hidden Files

Linux:
ls -a

Windows:
dir /a

Read File

Linux:
cat file.txt

Windows:
type file.txt

Find Executable

Linux:
which

Windows:
where

Network Information

Linux:
ip a

Windows:
ipconfig

## Cybersecurity Relevance

These commands are commonly used for:

- System Enumeration
- Incident Response
- Threat Hunting
- Digital Forensics
- System Administration
- Security Investigations

Before making security decisions, analysts gather information about:

- Users
- Operating System
- CPU Architecture
- Storage
- Network Configuration
- Files and Directories

This process is called Enumeration.

## Commands Learned

cd
cd ..
cd \
dir
dir /a
dir /a:h
dir /s filename
where
type
whoami
hostname
systeminfo
ipconfig
ipconfig /all

## What I Learned

- Navigate folders without using the GUI.
- Locate files when the path is unknown.
- Reveal hidden files and folders.
- Read file contents directly from CMD.
- Gather basic system information.
- Gather basic network information.
- Understand file attributes.
- Understand the difference between x86 and x64 systems.
- Perform basic Windows enumeration.

## Summary

Windows Command Prompt provides direct access to operating system functions through text commands. Understanding navigation, file discovery, system information, network information, and enumeration techniques is a foundational cybersecurity skill that applies to administration, investigation, incident response, and security analysis.  