# TryHackMe — Data Encoding

> **Room Description:** Learn how computers encode characters, from ASCII to Unicode's UTF.

---

## Learning Objectives

Upon completion of this room, you will understand:
- **ASCII** and its limitations
- **Unicode** and the concept of code points
- **UTF-8, UTF-16, and UTF-32** encoding formats
- **How emojis are encoded** under the hood
- **What causes weird gibberish characters** (*Mojibake* and replacement symbols)

---

## 1. ASCII (American Standard Code for Information Interchange)

Computers only process binary (`0`s and `1`s). **ASCII** was created in the 1960s as a standardized lookup table mapping English letters, digits, punctuation, and control signals to numbers.

- **Bit Width:** 7-bit encoding (`0` to `127`, totaling **128 characters**), typically stored inside an 8-bit byte (`0xxxxxxx`).
- **Control Characters (`0–31` & `127`):** Non-printable commands originally used for teletypes (e.g., `10` = Line Feed `\n`, `13` = Carriage Return `\r`, `127` = `DEL`).
- **Printable Characters (`32–126`):**
  - `32` = Space (`' '`)
  - `48–57` = Digits `0–9`
  - `65–90` = Uppercase `A–Z` (e.g., `'A'` = `65` = `0x41` = `01000001`)
  - `97–122` = Lowercase `a–z` (e.g., `'a'` = `97` = `0x61` = `01100001`)

### Limitations of ASCII
- Only supports basic English characters—no accented letters (`å`, `ä`, `ö`, `é`), Cyrillic, Arabic, CJK (Chinese/Japanese/Korean), or symbols.
- **Extended ASCII (8-bit, `128–255`):** Different regions invented incompatible code pages (such as **ISO-8859-1 / Latin-1** and **Windows-1252**) to use the extra 128 values, causing files opened on systems with a different code page to display corrupted text.

---

## 2. Unicode

**Unicode** is a universal character set designed to assign a unique number—called a **Code Point**—to every character across all human writing systems, mathematical symbols, and emojis.

- **Code Point Notation:** Written as `U+` followed by 4 to 6 hexadecimal digits (e.g., `U+0041` for `'A'`, `U+00E5` for `'å'`, `U+1F600` for `'😀'`).
- **Capacity:** Supports over **1.1 million** code points (`U+0000` to `U+10FFFF`), organized into **17 planes** of 65,536 code points each:
  - **Plane 0 (BMP — Basic Multilingual Plane):** `U+0000` to `U+FFFF` (most common modern scripts).
  - **Planes 1–16 (Supplementary Planes):** Historic scripts, musical notation, and emojis (e.g., **SMP** `U+10000` to `U+1FFFF`).
- **Key Distinction:** Unicode defines *what number* represents a character, while **UTF (Unicode Transformation Format)** defines *how that number is stored as bytes* in memory or on disk.

---

## 3. UTF-8, UTF-16, and UTF-32

| Encoding | Bytes per Character | Variable / Fixed | ASCII Compatible? | Common Use Cases |
| :--- | :--- | :--- | :--- | :--- |
| **UTF-8** | 1 to 4 bytes | Variable-length | **Yes** (1 byte = ASCII) | The web (98%+ of websites), Linux, JSON, modern APIs |
| **UTF-16** | 2 or 4 bytes | Variable-length | No (minimum 2 bytes) | Windows internals, C# / .NET strings, Java, JavaScript |
| **UTF-32** | 4 bytes | Fixed-length | No (always 4 bytes) | Internal string indexing where O(1) lookup is needed |

### How Each UTF Works
1. **UTF-8:**
   - Uses **1 byte** for standard ASCII (`0xxxxxxx`), making every valid ASCII file automatically valid UTF-8.
   - Uses **2 to 4 bytes** for higher code points using leading bit prefixes (`110xxxxx`, `1110xxxx`, `11110xxx`) followed by continuation bytes (`10xxxxxx`).
2. **UTF-16:**
   - Represents BMP characters (`U+0000` to `U+FFFF`) in **2 bytes** (1 code unit).
   - Represents supplementary characters (`U+10000` and above, such as emojis) using **4 bytes** via a **Surrogate Pair** (a high surrogate `0xD800–0xDBFF` + a low surrogate `0xDC00–0xDFFF`).
   - Susceptible to byte-order differences (**Big Endian `UTF-16BE`** vs. **Little Endian `UTF-16LE`**), often marked at the start of a file with a **BOM (Byte Order Mark: `U+FEFF`)**.
3. **UTF-32:**
   - Stores every single code point in a fixed **4-byte (32-bit)** integer. Simple to index, but wastes up to 4x memory for English/ASCII text.

---

## 4. How Emoji Is Encoded

Emojis are standard Unicode characters located primarily in the Supplementary Multilingual Plane (`U+1F000` and above), requiring **4 bytes in UTF-8** or a **surrogate pair (4 bytes) in UTF-16**.

### Simple Single-Code-Point Emoji
- **Grinning Face (`😀`):**
  - **Unicode Code Point:** `U+1F600`
  - **UTF-8 Bytes (Hex):** `F0 9F 98 80` (4 bytes)
  - **UTF-16 Surrogate Pair:** `D83D DE00` (4 bytes)

### Complex & Composite Emojis
Many modern emojis are built by chaining multiple code points together:
- **Skin Tone Modifiers (Fitzpatrick Scale):** Base emoji + skin tone code point (`U+1F3FB` to `U+1F3FF`).
  - Example: `👋` (`U+1F44B`) + `🏽` (`U+1F3FD`) = `👋🏽`
- **Zero-Width Joiner (`ZWJ`, `U+200D`):** Glues multiple emojis into a single rendered glyph.
  - Example: `👨` (`U+1F468`) + `ZWJ` (`U+200D`) + `💻` (`U+1F4BB`) = `👨‍💻` (Technologist)
- **Flag Emojis:** Formed by pairing two **Regional Indicator Symbols** (`U+1F1E6` to `U+1F1FF` for `A–Z`).
  - Example: `🇸` (`U+1F1F8`) + `🇪` (`U+1F1EA`) = `🇸🇪` (Sweden)

---

## 5. What Causes Weird Gibberish Characters?

### A. Encoding Mismatch (*Mojibake*)
**Mojibake** occurs when text is **encoded** using one character encoding (e.g., UTF-8) and **decoded/displayed** using a different encoding (e.g., Windows-1252 or ISO-8859-1).

- **Example:**
  - The character `é` (`U+00E9`) is stored in **UTF-8** as two bytes: `0xC3 0xA9`.
  - If a program mistakenly reads those two bytes as **Windows-1252**, `0xC3` maps to `Ã` and `0xA9` maps to `©`.
  - Result: **`é`** turns into **`Ã©`** (or **`😀`** turns into **`ðŸ˜€`**).

### B. Missing Glyphs or Invalid Byte Sequences (``)
- **Replacement Character (`U+FFFD` — ``):** Displayed when a decoder encounters corrupted/truncated bytes that are invalid in the expected encoding (e.g., reading raw Latin-1 bytes as UTF-8).
- **Tofu Boxes (`□`):** Occurs when the encoding is decoded properly, but the system's installed **font** lacks a visual glyph for that Unicode code point.

---

## Quick Command-Line Inspection Cheatsheet

```bash
# Check a file's detected character encoding on Linux
file -i example.txt

# View raw hexadecimal bytes of a string in UTF-8
printf "Aå😀" | xxd

# Convert a file from ISO-8859-1 (Latin-1) to UTF-8
iconv -f ISO-8859-1 -t UTF-8 input.txt -o output.txt

# Inspect code points and UTF-8 bytes in Python 3
python3 -c 's = "👨‍💻"; print([hex(ord(c)) for c in s], s.encode("utf-8"))'
```

---

## Security Relevance (Why This Matters in Cyber Security)

- **WAF & Filter Bypasses:** Overlong UTF-8 encodings, homoglyphs (IDN homograph attacks using Cyrillic characters that look identical to Latin letters), and Unicode normalization quirks (`NFC` vs. `NFKC`) can bypass naive input sanitization.
- **Forensics & Malware Analysis:** Strings inside binaries may be stored in **UTF-16LE** (standard Windows wide strings)—running `strings -e l file.exe` reveals hidden strings missed by default ASCII extraction.
  