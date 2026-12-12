# 🔐 PassGuard — Password Strength & Breach Checker

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Status](https://img.shields.io/badge/Status-Week%201%20Complete-brightgreen)
![License](https://img.shields.io/badge/Use-Educational-orange)

A simple command-line Python tool that scores a password's strength and gives specific tips to make it stronger — built as Week 1 of the SkillMe Remote Cybersecurity Internship.

| | |
|---|---|
| **Author** | Maryam Batool |
| **Program** | SkillMe Remote Cybersecurity Internship — Offer ID `0F-2331-67D8-8F2E-C219` |
| **Module** | Week 1 — Password Strength Rules in Python |
| **Date** | 12 December 2026 |

---

## ⚠️ Legal and Ethical Note

Scanning or attacking systems you do not own or do not have written permission to test is illegal. This project only runs locally on your own machine and only checks passwords you type in yourself — it does not test, scan or attack any website, account or system belonging to anyone else. Never enter a real password you actually use; always test with made-up example passwords.

## ✨ What it does

- Scores a password out of **6 points** based on length, lowercase, uppercase, digits and symbols.
- Rates it as **Weak**, **Medium** or **Strong**.
- Prints specific tips for each missing rule (e.g. *"Add at least one symbol"*).
- Reads the password with `getpass.getpass()` so it is **never shown on screen**.
- 🎯 **Stretch goal:** checks the password against a small list of common passwords in `common_passwords.txt` and immediately flags a match as Weak.

## 🚀 Setup

```bash
# Clone the repo
git clone https://github.com/hafizabatool056-create/passguard.git
cd passguard

# Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate

# No external packages needed — getpass is part of Python's standard library
```

## ▶️ Usage

```bash
python passguard.py
```

You'll be prompted to enter a password (hidden input). Example output:

```
Enter a password to check (input hidden):
Score: 2/6
Rating: Weak

Tips to improve it:
  - Make it at least 8 characters long (12+ is better).
  - Add at least one uppercase letter.
  - Add at least one symbol (e.g. ! @ # $ %).
```

## 🧩 How it's built

Each rule is its own small, testable function:

| Function | Checks |
| --- | --- |
| `check_length(pw)` | Returns 0-2 points based on password length |
| `has_lowercase(pw)` | At least one lowercase letter |
| `has_uppercase(pw)` | At least one uppercase letter |
| `has_digit(pw)` | At least one digit |
| `has_symbol(pw)` | At least one symbol |
| `is_common_password(pw, list)` | Matches a known common password |

`score_password()` combines these into a total score and maps it to a Weak/Medium/Strong rating with tailored tips.

| Score | Rating |
| --- | --- |
| 0 – 2 | 🔴 Weak |
| 3 – 4 | 🟡 Medium |
| 5 – 6 | 🟢 Strong |

## 📚 What I learned

- The basics of what makes a password weak: short length, no variety of character types, and predictability (common passwords).
- How to read sensitive input safely in Python with `getpass`.
- Breaking a problem into small, testable functions instead of one large block of code.

## 🔗 Resources

- [OWASP Authentication Cheat Sheet](https://owasp.org/) — beginner-friendly guidance on password policies.
- [LinkedIn post](https://lnkd.in/p/d5zBqV5J) — submission post for this task.
