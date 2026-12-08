# Password Strength & Leak Auditor with a high-entropy password generator

A Python command-line security utility that evaluates password resilience, checks credentials against known data breaches using privacy-preserving `k-anonymity`, and generates cryptographically strong passwords.

---

## Key Features

- **Password Complexity & Pattern Auditing:** Scores passwords by analyzing length, character diversity (uppercase, lowercase, digits, symbols), and predictable keyboard/dictionary patterns (such as `qwerty`, `123`, and common weak strings).
- **Privacy-First Breach Detection (`k-Anonymity`):** Integrates with the [Have I Been Pwned (HIBP)](https://haveibeenpwned.com) Pwned Passwords API to check if a password has appeared in known data leaks without transmitting sensitive credentials over the network.
- **Strong Password Generator:** Generates customizable, high-entropy passwords with mixed character sets to replace compromised or weak credentials immediately.

---

## How `k-Anonymity` Protects User Privacy

To prevent exposing sensitive credentials during breach lookups, this application implements the **k-anonymity** model:

1. **Local SHA-1 Hashing:** The password is hashed locally on the user's machine using **SHA-1**.
2. **Prefix Transmission:** Only the **first 5 characters** of the SHA-1 hash are sent via HTTPS GET request to the HIBP range endpoint.
3. **Local Suffix Matching:** The API returns all breached hash suffixes matching that 5-character prefix. The script checks locally whether the remaining 35 characters of the user's hash appear in the returned list.

Neither the plain-text password nor the complete SHA-1 hash ever leaves the user's device.

---

## Tech Stack

- **Language:** Python 3.x
- **Libraries:** `hashlib`, `requests`, `re`, `getpass`, `secrets` / `random` *(adjust to match your imports)*
- **External API:** Have I Been Pwned Pwned Passwords API v3
- **Version Control:** Git & GitHub

---

## Getting Started

### Prerequisites
- Python 3.8 or higher
- `requests` library (`pip3 install requests`)

### Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com[your-username]/[repo-name].git
   cd [repo-name]
   ```

2. **Install dependencies:**
   ```bash
   pip3 install requests
   ```

3. **Run the application:**
   ```bash
   python3 auditor.py
   ```

---

## Example Output

```text
=== Password Strength & Leak Auditor ===
1. Audit an existing password
2. Generate a high-entropy password
3. Exit
Choose an option (1-3): 1

Enter password to audit (input hidden): 

Auditing...

[Strength Results]
Rating:  Very Weak
Length:  11 characters
Entropy: 36.96 bits

[Breach Check]
WARNING: Found in 14 data breaches! Do not use this password.

[Recommendations]
- Change this password immediately.
- Add uppercase letters.
- Make it at least 12 characters long.
- Contains predictable sequence ('qwerty').
- Contains a predictable year.
```

---

## Future Improvements

- [ ] Add **Shannon entropy** bit-strength calculations alongside rule-based scoring.
- [ ] Write automated unit tests using `pytest` for edge cases and pattern checks.
- [ ] Build a lightweight desktop GUI (Tkinter) or local web interface (Flask).

---

## Author

**Ibrahim Salad**  
Aspiring Software Engineer | [LinkedIn](https://linkedin.com/in/ibrahim-salad-a47142455/)
