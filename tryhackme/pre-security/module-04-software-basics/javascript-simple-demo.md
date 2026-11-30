TRYHACKME ROOM: JAVASCRIPT: SIMPLE DEMO

==================================================
ROOM OVERVIEW
==================================================

This room introduces the basic building blocks of JavaScript programming.

Learning Objectives:
- Learn about JavaScript variables
- Understand how conditional statements are used
- See iteration (loops) in action

==================================================
WHAT IS JAVASCRIPT?
==================================================

JavaScript is a programming language primarily used to add interactivity to websites and web applications.

Common uses:
- Interactive web pages
- Form validation
- Dynamic content updates
- Automation
- Browser-based applications

JavaScript is one of the most widely used programming languages and is heavily used in modern web development.

==================================================
VARIABLES
==================================================

A variable is a container used to store data.

Example:

let username = "Bozhidar";

Here:
- let = creates a variable
- username = variable name
- "Bozhidar" = stored value

Common data types:

Text (String)

let name = "Bozhidar";

Number

let age = 25;

Boolean

let loggedIn = true;

Boolean values can only be:

true
false

Why variables matter:

Variables allow programs to store information such as:
- Usernames
- Passwords
- IP addresses
- Log entries
- Scan results

==================================================
CONDITIONAL STATEMENTS
==================================================

Conditional statements allow a program to make decisions.

Basic Example:

let age = 20;

if (age >= 18) {
    console.log("Adult");
}

How it works:

1. Check whether age is greater than or equal to 18
2. If true, execute the code block
3. If false, skip the code block

Example with Else:

let age = 16;

if (age >= 18) {
    console.log("Adult");
}
else {
    console.log("Minor");
}

Output:

Minor

Cybersecurity Examples:

IF login succeeds
THEN grant access

IF login fails multiple times
THEN create alert

IF malware is detected
THEN quarantine file

==================================================
LOOPS (ITERATION)
==================================================

A loop repeats a block of code automatically.

Without a loop:

console.log("Hello");
console.log("Hello");
console.log("Hello");
console.log("Hello");
console.log("Hello");

With a loop:

for (let i = 0; i < 5; i++) {
    console.log("Hello");
}

==================================================
FOR LOOP BREAKDOWN
==================================================

Example:

for (let i = 0; i < 5; i++) {
    console.log(i);
}

Part 1:

let i = 0

Creates the starting value.

Part 2:

i < 5

Loop continues while this condition is true.

Part 3:

i++

Increase i by 1 after each iteration.

Output:

0
1
2
3
4

==================================================
WHY LOOPS ARE IMPORTANT
==================================================

Loops are essential for automation.

Cybersecurity examples:

- Scanning multiple IP addresses
- Processing log files
- Checking hundreds of ports
- Searching events in SIEM systems
- Automating repetitive tasks

==================================================
SIMPLE PROGRAM EXAMPLE
==================================================

let user = "Bozhidar";
let age = 25;

if (age >= 18) {
    console.log(user + " is an adult.");
}

Output:

Bozhidar is an adult.

This example combines:
- Variables
- Stored data
- Conditional logic
- Program flow

==================================================
KEY TERMS
==================================================

Variable
A container for storing data.

String
Text data.

Number
Numeric data.

Boolean
True or False value.

If Statement
Runs code when a condition is true.

Else Statement
Runs alternative code when a condition is false.

Loop
Repeats code automatically.

Iteration
One execution cycle of a loop.

==================================================
ROOM SUMMARY
==================================================

This room introduced three core JavaScript concepts:

1. Variables store information.
2. Conditional statements allow decision making.
3. Loops automate repetitive tasks.

These concepts form the foundation of JavaScript programming and are commonly used in web development, scripting, automation, and cybersecurity tools.

Author: Bozhidar Nikolchev
Course: TryHackMe - JavaScript: Simple Demo
Category: Programming Fundamentals
Status: Completed  