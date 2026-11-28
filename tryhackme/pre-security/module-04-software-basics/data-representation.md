# TryHackMe: Data Representation

> **Room Overview:** Learn about how computers represent numbers and colors using binary, hexadecimal, and octal systems.

---

## 🎯 Learning Objectives
- [x] Representing 8 colors
- [x] Representing 16 million colors
- [x] Binary numbers
- [x] Hexadecimal numbers
- [x] *(Optional)* Octal numbers

---

## 🎨 Representing Colors

Computers display colors by combining different intensities of three primary light channels: **Red**, **Green**, and **Blue** (RGB).

### 1. Representing 8 Colors (3-Bit Color)
In a simplified model where each color channel only has two states—**ON (`1`)** or **OFF (`0`)**—we use **3 bits** (1 bit per channel) to get $2^3 = 8$ possible color combinations:

| Binary (`RGB`) | Red | Green | Blue | Resulting Color |
| :--- | :---: | :---: | :---: | :--- |
| `000` | Off | Off | Off | Black |
| `001` | Off | Off | On | Blue |
| `010` | Off | On | Off | Green |
| `011` | Off | On | On | Cyan |
| `100` | On | Off | Off | Red |
| `101` | On | Off | On | Magenta |
| `110` | On | On | Off | Yellow |
| `111` | On | On | On | White |

### 2. Representing 16 Million Colors (24-Bit True Color)
To represent realistic shades, each RGB channel is given **8 bits (1 byte)** instead of 1 bit.
- **8 bits** allows $2^8 = 256$ brightness levels per channel (ranging from `0` to `255`).
- **3 channels × 8 bits = 24 bits** total per pixel.
- **Total colors:** $256 \times 256 \times 256 = 16,777,216$ colors.

### 3. Hexadecimal Color Codes (`#RRGGBB`)
Reading 24 binary digits for every color is tedious, so developers use **Hexadecimal** (Base-16), where **2 hex digits = 1 byte (8 bits)**.
- **Example:** `#EB0037`
  - `EB` (Red) = `1110 1011` in binary (`235` in decimal)
  - `00` (Green) = `0000 0000` in binary (`0` in decimal)
  - `37` (Blue) = `0011 0111` in binary (`55` in decimal)

---

## 🔢 Number Systems

Computers process data using electrical states (`0` and `1`), while humans use more compact number bases to read and write that data.

| Number System | Base | Allowed Digits | Place Values (Right to Left) |
| :--- | :---: | :--- | :--- |
| **Binary** | Base-2 | `0`, `1` | $2^0, 2^1, 2^2, 2^3 \dots$ ($1, 2, 4, 8 \dots$) |
| **Octal** | Base-8 | `0`–`7` | $8^0, 8^1, 8^2, 8^3 \dots$ ($1, 8, 64, 512 \dots$) |
| **Decimal** | Base-10 | `0`–`9` | $10^0, 10^1, 10^2, 10^3 \dots$ ($1, 10, 100, 1000 \dots$) |
| **Hexadecimal** | Base-16 | `0`–`9`, `A`–`F` | $16^0, 16^1, 16^2, 16^3 \dots$ ($1, 16, 256, 4096 \dots$) |

### Binary Numbers (Base-2)
- Each digit is a **bit** (`0` or `1`).
- **8 bits = 1 Byte** (maximum value: `11111111` = `255`).
- **Conversion Example (`10110101` to Decimal):**
  $$(1 \times 128) + (0 \times 64) + (1 \times 32) + (1 \times 16) + (0 \times 8) + (1 \times 4) + (0 \times 2) + (1 \times 1) = 181$$

### Hexadecimal Numbers (Base-16)
- Uses `0–9` for values 0 to 9, and `A–F` for values 10 to 15 (`A=10, B=11, C=12, D=13, E=14, F=15`).
- **1 Hex digit = 4 bits (a nibble)**.
- **2 Hex digits = 8 bits (1 byte)** (maximum value: `FF` = `255`).
- **Conversion Example (`AB` to Decimal):**
  $$(10 \times 16^1) + (11 \times 16^0) = 160 + 11 = 171$$

### *(Optional)* Octal Numbers (Base-8)
- Uses digits `0` through `7`.
- **1 Octal digit = 3 bits** (since $2^3 = 8$).
- Less common than hexadecimal today, though still seen in areas like Linux file permissions (e.g., `chmod 755`).
- **Conversion Example (`124` in Octal to Decimal):**
  $$(1 \times 8^2) + (2 \times 8^1) + (4 \times 8^0) = 64 + 16 + 4 = 84$$

---

## 📌 Key Takeaways & Cybersecurity Relevance
- **1 Byte = 8 Bits = 2 Hex Digits** (`00` to `FF`).
- Understanding binary and hex is essential for reading **packet captures**, **file signatures (magic bytes)**, **memory dumps**, **IP subnetting**, and **hex color/encoding formats**.
  