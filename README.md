# Password_Strength_Checker
Built a web-based password security analyzer that uses entropy calculation and simulated attack patterns to estimate how long a password would take to crack. The tool detects weak credentials by modeling Hashcat-style brute-force and dictionary attack techniques, while also providing real-time actionable strength feedback to guide users.

---

## About

I built this as part of my cybersecurity learning path focused on ethical hacking and penetration testing. The idea came from understanding how attackers actually evaluate passwords — using the same logic behind tools like Hashcat and Hydra. So instead of a basic checker that just counts characters, this tool thinks like an attacker.

---

## Features

- Real-time strength analysis as you type
- Entropy calculation (bits of randomness)
- Crack time estimation for 4 attack types:
  - Dictionary Attack (1M guesses/sec)
  - Brute Force CPU (100M guesses/sec)
  - GPU Cluster (100B guesses/sec)
  - Hydra Online Attack (1K guesses/sec)
- Common password detection (rockyou.txt wordlist logic)
- 8-point security criteria checklist
- Vulnerability warnings and fix recommendations
- Show/hide password toggle
- Matrix-style terminal UI

---

## How It Works

**Entropy** is calculated based on the character set used:
- Lowercase a-z → 26 chars
- Uppercase A-Z → 26 chars
- Numbers 0-9 → 10 chars
- Symbols → 32 chars

Formula: `entropy = length × log2(charset_size)`

**Crack time** is estimated as:
`(charset ^ length) / 2 / attack_speed`

The `/2` represents the average case — an attacker finds the password halfway through all combinations.

---

## Security Checks

| Check | Condition |
|---|---|
| Minimum length | 8+ characters |
| Recommended length | 12+ characters |
| Uppercase letters | At least one A-Z |
| Lowercase letters | At least one a-z |
| Numbers | At least one 0-9 |
| Special symbols | At least one !@#$%... |
| No repeated chars | No "aaa" patterns |
| No sequential patterns | No "abc", "123" patterns |

---

## Tech Stack

- HTML, CSS, JavaScript (vanilla)
- No frameworks, no libraries
- Single file — runs directly in browser

---

## How to Run

1. Download `password-strength-checker.html`
2. Open it in any browser
3. Start typing a password

No setup, no install, no server needed.

---

## Project Context

This project is part of my **Target 🔥 Project** — a 3-month self-driven roadmap to become job-ready in penetration testing by May 2026. The goal was to build something that demonstrates real understanding of attack mechanics, not just surface-level password validation.

---

## What I Learned

- How entropy measures password randomness
- How brute force and dictionary attacks work at different speeds
- Why password length matters more than complexity alone
- How tools like Hashcat approach password cracking

---

## Author

Built by — [Jethin]  
Cybersecurity Enthusiast 
