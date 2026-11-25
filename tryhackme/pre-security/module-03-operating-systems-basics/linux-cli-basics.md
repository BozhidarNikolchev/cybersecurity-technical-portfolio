# Linux CLI Basics

## Room Overview

Linux command-line skills are fundamental in cybersecurity because a large percentage of servers, cloud systems, networking appliances, security monitoring platforms, and penetration testing environments run Linux operating systems. Security professionals frequently interact with systems through a terminal rather than a graphical interface.

This room introduces the Linux terminal, filesystem navigation, and essential commands used to interact with the operating system.

---

## Learning Objectives

- Understand what the Linux terminal is and its purpose.
- Become comfortable interacting with a Linux environment.
- Navigate through the Linux filesystem using basic commands.

---

## What Is the Linux Terminal?

The terminal is a text-based interface used to communicate with the operating system.

Instead of using buttons, menus, and graphical windows, commands are typed directly and executed by the system.

Example:

pwd

Output:

/home/user

The command is processed by a shell, which acts as an interpreter between the user and the operating system.

---

## What Is a Shell?

A shell is a program that accepts commands and executes them.

Common Linux shells:

- Bash (Bourne Again Shell)
- Zsh
- Fish
- Sh

Bash is the most commonly used shell and is the default shell on many Linux distributions.

---

## Linux Filesystem Structure

Linux uses a hierarchical filesystem structure that starts from the root directory.

Root Directory:

/

All files and directories exist beneath the root directory.

Example Structure:

/

├── home
├── etc
├── var
├── tmp
├── usr
└── root

Unlike Windows, Linux does not use drive letters such as C: or D:.

---

## Important Directories

### /

The root of the entire filesystem.

### /home

Contains personal user directories.

Example:

/home/bozhidar

### /root

Home directory of the root (administrator) account.

### /etc

Contains system-wide configuration files.

Examples:

/etc/passwd
/etc/hosts

### /var

Contains variable system data such as logs.

Common location:

/var/log

### /tmp

Used to store temporary files.

### /usr

Contains installed applications, libraries, and utilities.

---

## Essential Navigation Commands

### pwd

Print Working Directory

Displays the current directory.

Example:

pwd

Output:

/home/user

---

### ls

List directory contents.

Example:

ls

Possible Output:

Documents
Downloads
Pictures

Useful Variations:

ls -l

Display detailed information.

ls -a

Display hidden files.

ls -la

Display detailed information including hidden files.

---

### cd

Change Directory

Move between directories.

Examples:

cd Documents

Move into Documents.

cd ..

Move one directory up.

cd ~

Move to user's home directory.

cd /

Move to the root directory.

---

## Understanding Paths

### Absolute Paths

Start from the root directory.

Example:

/home/user/Documents/report.txt

The complete location is specified.

### Relative Paths

Start from the current working directory.

Example:

Documents/report.txt

Dependent on current location.

---

## Hidden Files

Linux uses a dot (.) at the beginning of a filename to indicate hidden files.

Examples:

.bashrc
.profile
.gitconfig

To view hidden files:

ls -a

---

## Why Filesystem Navigation Matters in Cybersecurity

Many cybersecurity tasks require locating files, logs, configurations, scripts, and evidence during investigations.

Examples:

Security Logs:

/var/log

User Information:

/home

System Configuration:

/etc

Temporary Malware Files:

/tmp

Understanding where information is stored greatly improves investigation and troubleshooting capabilities.

---

## Practical Examples

Check current directory:

pwd

View files:

ls

View hidden files:

ls -a

Move into a directory:

cd Documents

Move back:

cd ..

Return to home directory:

cd ~

Move to root:

cd /

---

## Key Takeaways

- Linux is a command-line-driven operating system.
- The terminal provides direct interaction with the OS.
- Bash is the most common Linux shell.
- The filesystem starts at the root directory (/).
- pwd displays the current location.
- ls lists files and folders.
- cd is used for navigation.
- Absolute paths start from /.
- Relative paths depend on the current working directory.
- Hidden files begin with a dot (.).
- Filesystem navigation is an essential cybersecurity skill.

---

## Cybersecurity Relevance

Linux command-line proficiency is required for:

- SOC Analyst
- Cybersecurity Analyst
- Incident Response Analyst
- Threat Hunter
- Penetration Tester
- Security Engineer
- Cloud Security Engineer
- Digital Forensics Analyst

Most security tools, servers, SIEM platforms, cloud workloads, and penetration testing environments require Linux proficiency.

---

## Commands Learned

pwd

ls

ls -l

ls -a

ls -la

cd

cd ..

cd ~

cd /

---

## Room Summary

This room introduced the Linux command-line interface, filesystem structure, directory navigation, path concepts, and basic Linux commands. These concepts form a foundation for future Linux administration, security monitoring, incident response, and penetration testing activities.  