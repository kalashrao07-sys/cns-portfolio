# CNS Lab Portfolio

Interactive portfolio for the **Cryptography and Network Security** laboratory (26ECAC305), Academic Year 2026–27.

**Live site:** [Open the Google Sites portfolio](https://sites.google.com/kletech.ac.in/02fe24bci053-cns-portfolio/home)

| | |
|---|---|
| **Name** | Kalash Rao |
| **SRN** | 02FE24BCI053 |
| **Roll No. / Division** | 053 / D |
| **Faculty In-charge** | Prof. U. V. Somanatti |
| **Department** | Computer Science and Engineering (AI), KLE Technological University |

## About
The portfolio has a home page (profile, course overview, index) and one page for each of the ten experiments. Each page covers the problem statement, procedure, program or commands, output and analysis, with a short quiz.

## Experiments

| No. | Experiment | What it covers | On the page |
|---|---|---|---|
| 1 | Symmetric Key Algorithms | Caesar, Monoalphabetic, Playfair, Hill, Mini AES, Simplified DES (ECB and CBC) and RC4, with their performance and security | Python programs run in the browser |
| 2 | Asymmetric Key Algorithms | RSA key generation, encryption and decryption; Diffie–Hellman shared secret | Browser replicas of the C programs |
| 3 | Cryptographic Hash Functions | SHA-512 integrity checking and HMAC-SHA-512 authentication with OpenSSL | Browser replica of the C program |
| 4 | Digital Signature Algorithms | RSA and DSA signing, verification and tamper detection with OpenSSL | Browser replica of the C program |
| 5 | TLS Handshake Analysis | Client Hello, Server Hello and encrypted data in Wireshark, compared with plain HTTP | Step-by-step filters with recorded captures |
| 6 | PKI Demonstration | Root CA, Intermediate CA and server certificate; chain verification with OpenSSL | Step-by-step commands with recorded output |
| 7 | Firewall and Traffic Filtering using iptables | Role-based, default-deny firewall across three systems with a live dashboard | Browser simulation of the firewall and dashboard |
| 8 | Intrusion Detection using Snort | Custom rules for ICMP, TCP SYN and SQL injection patterns; rule refinement | Step-by-step commands with recorded alerts |
| 9 | JWT Authentication and OAuth 2.0 | Authorization Code flow with PKCE, scopes, roles, expiry and refresh-token rotation | Browser simulation: login, consent, dashboard, attack tests |
| 10 | Post-Quantum Cryptography | ML-KEM-768, ML-DSA-65, benchmarks and a hybrid X25519 + ML-KEM flow | Step-by-step commands with recorded output |

Test credentials for Experiment 9 (demo only): `student` / `password123`.

## Files
- `home.html`: home page
- `exp01.html` to `exp10.html`: experiment pages

Each file is self-contained. Experiment 1 needs an internet connection to load Python. Simulations and replicas run entirely in the browser and do not contact a real server or firewall.
