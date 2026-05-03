# Luhn — Ruxcon CTF 2015 SQLi

> Boolean-based blind SQL injection via Luhn-valid credit card payloads  

> Based on [PentesterLab: Luhn](https://pentesterlab.com/exercises/luhn)


The target endpoint accepts a credit card number and returns a different response when the card is flagged as compromised. This difference acts as a **boolean oracle**.

Payload is injected into the `cc` field, wrapped in a Luhn-valid string to pass server-side checksum validation. Data is extracted bit by bit — 7 oracle calls per character, 7 per integer bit.

---

## Usage

```bash
pip install requests
python3 exploit.py <target-url>
```
---


## Disclaimer

For CTF challenges and authorized penetration testing only. Do not use against systems you do not have explicit permission to test.