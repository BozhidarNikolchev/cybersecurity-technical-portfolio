# TryHackMe — Python: Simple Demo

> **Room Description:** Explore what a basic Python program looks like.

---

## Learning Objectives

Upon completion of this room, you will understand:
- What a **basic Python program** looks like (syntax, indentation, and execution)
- How **Python variables** and data types work
- How **conditional statements** (`if`, `elif`, `else`) control program flow
- How **iteration (loops)** (`for` and `while`) repeats actions

---

## 1. Basic Python Program Structure

Python is an interpreted, high-level programming language known for clean, readable syntax.

- **No Curly Braces or Semicolons:** Unlike C# or C++, Python uses **indentation** (4 spaces by convention) to define code blocks instead of `{ }` and does not require `;` at the end of lines.
- **Comments:** Single-line comments start with `#`.
- **Running a Script:** Save code in a `.py` file and run it from the terminal:
  ```bash
  python3 demo.py
  ```

```python
# A simple Python program
print("Hello, TryHackMe!")
```

---

## 2. Python Variables & Data Types

Variables store data in memory. Python is **dynamically typed**, meaning you do not declare a variable's type before assigning a value—Python infers it automatically.

```python
target_ip = "10.10.14.5"   # str (String)
port = 80                  # int (Integer)
response_time = 0.042      # float (Decimal number)
is_open = True             # bool (Boolean: True or False)
open_ports = [22, 80, 443] # list (Ordered collection)
```

### Variable Naming Rules
- Must start with a letter or underscore (`_`), never a number.
- Case-sensitive (`port` and `Port` are different variables).
- Standard convention is **`snake_case`** (lowercase words separated by underscores).

### String Formatting (f-strings) & User Input
```python
username = input("Enter your username: ")  # input() always returns a str
attempts = int(input("Max attempts: "))    # Cast to int for numbers

print(f"User {username} allowed {attempts} login attempts.")
```

---

## 3. Conditional Statements (`if`, `elif`, `else`)

Conditional statements allow a program to make decisions based on whether an expression evaluates to `True` or `False`.

```python
port = 22

if port == 22:
    print("SSH service detected.")
elif port == 80 or port == 443:
    print("Web service detected.")
else:
    print("Other service.")
```

### Common Comparison & Logical Operators

| Operator | Meaning | Example |
| :--- | :--- | :--- |
| `==` | Equal to | `status == 200` |
| `!=` | Not equal to | `role != "guest"` |
| `<` / `>` | Less than / Greater than | `attempts < 3` |
| `<=` / `>=` | Less/Greater than or equal to | `age >= 18` |
| `and` | Both conditions must be `True` | `is_admin and is_active` |
| `or` | At least one condition is `True` | `port == 80 or port == 443` |
| `not` | Inverts a boolean value | `not is_blocked` |

---

## 4. Iteration (Loops)

Loops repeat a block of code multiple times without duplicating lines.

### A. `for` Loop (Iterating Over Sequences or Ranges)
Used when you want to step through items in a list or repeat an action a fixed number of times using `range()`.

```python
# Loop through a list
ports = [21, 22, 80, 443]
for port in ports:
    print(f"Scanning port {port}...")

# Loop through a range of numbers (1 to 5)
for attempt in range(1, 6):
    print(f"Connection attempt #{attempt}")
```

### B. `while` Loop (Condition-Based Repetition)
Repeats as long as a condition remains `True`.

```python
counter = 3

while counter > 0:
    print(f"Starting scan in {counter}...")
    counter -= 1

print("Scan started!")
```

### Loop Control Keywords
- **`break`:** Exits the loop immediately.
- **`continue`:** Skips the rest of the current iteration and jumps to the next one.

---

## 5. Putting It All Together (Simple Demo Script)

```python
# Simple Port Status Checker Demo
target = "10.10.25.12"
common_ports = [21, 22, 23, 80, 443, 3389]
open_ports = [22, 80, 443]

print(f"Starting basic scan on {target}...\n")

for port in common_ports:
    if port in open_ports:
        print(f"[+] Port {port} is OPEN")
    else:
        print(f"[-] Port {port} is closed")

print("\nScan complete.")
```

### Expected Output
```text
Starting basic scan on 10.10.25.12...

[-] Port 21 is closed
[+] Port 22 is OPEN
[-] Port 23 is closed
[+] Port 80 is OPEN
[+] Port 443 is OPEN
[-] Port 3389 is closed

Scan complete.
```
  