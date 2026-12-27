# Introduction to Information Security (IS-201)

Course materials for **IS-201 — Introduction to Information Security** (titled *Introduction to Information Security Engineering* on the course handout), a foundational undergraduate course taught by **Ammar Hassan** in the Department of Information Security, **Military College of Signals (MCS), National University of Sciences & Technology (NUST)**.

The course introduces the dynamic field of information security to first-time students: the CIA triad and core security properties, basic cryptography, the threat landscape, social engineering, access control, classical security models, the cyber attack lifecycle, web security, and online privacy. It blends theory with hands-on practical work (CTF challenges, OSINT exercises, and guided labs on well-known platforms) and a strong emphasis on ethics.

- **Programme:** BE Information Security (BEIS)
- **Credit hours:** 3 (theory)
- **Instructor:** Ammar Hassan · `ammar.hassan@mcs.nust.edu.pk`
- **Delivered:** Fall 2024 (also offered Fall 2023 / Summer 2024)

> **Tip:** every file below is a clickable link — click to open or download it directly.

---

## Course learning outcomes

| # | Outcome | Bloom |
|---|---------|-------|
| CLO 1 | Explain the basic concepts of information security engineering and the role of risk-assessment methodologies | C-2 |
| CLO 2 | Apply the basic principles of confidentiality, integrity, availability, authentication and access control in designing and analyzing secure systems | C-3 |
| CLO 3 | Carry out secure-systems evaluation and assurance, assessing the impact of standards and best practices on this process | C-4 |

See the full [course handout](course-handout.pdf) for the weekly plan and policies.

---

## Lectures

| # | Lecture | Slides |
|---|---------|--------|
| 1 | Introduction — threat landscape, surveillance (Snowden/PRISM/Five Eyes), nation-state attacks, assets · threats · vulnerability · risk | [01-introduction.pdf](lectures/01-introduction.pdf) |
| 2 | Information Security Fundamentals | [02-information-security-fundamentals.pdf](lectures/02-information-security-fundamentals.pdf) |
| 3 | Basic Cryptography | [03-basic-cryptography.pdf](lectures/03-basic-cryptography.pdf) |
| 4 | Information Security Threats and Attacks | [04-information-security-threats-and-attacks.pdf](lectures/04-information-security-threats-and-attacks.pdf) |
| 5 | Social Engineering | [05-social-engineering.pdf](lectures/05-social-engineering.pdf) |
| 6 | Access Control | [06-access-control.pdf](lectures/06-access-control.pdf) |
| 7 | Classical Security Models — Bell-LaPadula, Biba, Clark-Wilson | [07-classical-security-models.pdf](lectures/07-classical-security-models.pdf) |
| 8 | Breaking the Cyber Attack Lifecycle | [08-breaking-the-cyber-attack-lifecycle.pdf](lectures/08-breaking-the-cyber-attack-lifecycle.pdf) |
| 9 | Introduction to Web & Web Security | [09-introduction-to-web-and-web-security.pdf](lectures/09-introduction-to-web-and-web-security.pdf) |
| 10 | Basic Web Security | [10-basic-web-security.pdf](lectures/10-basic-web-security.pdf) |
| 11 | Preserving Privacy | [11-preserving-privacy.pdf](lectures/11-preserving-privacy.pdf) |

---

## Assignments

### Fall 2024

| Assignment | Focus | File |
|------------|-------|------|
| 1 | Major information-security incident — research a recent incident and explain its root causes, effects, methodology and prevention | [assignment-1.pdf](assignments/fall-2024/assignment-1.pdf) |
| 2 — *Crypto Genius* | picoCTF cryptography challenges (Caesar, ROT13, …) and dumping Windows account hashes | [assignment-2-crypto.pdf](assignments/fall-2024/assignment-2-crypto.pdf) |
| 3 — *Master the Basics* | OverTheWire **Bandit**, TryHackMe **Advent of Cyber**, and drafting a cyber-security policy (NIST) | [assignment-3.pdf](assignments/fall-2024/assignment-3.pdf) |
| Make-up | Solve a **Hack The Box** machine end to end | [makeup-assignment.pdf](assignments/fall-2024/makeup-assignment.pdf) |

### Summer 2024

| Assignment | Focus | File |
|------------|-------|------|
| 1 — *Image OSINT* | Find the common link across image sets (open-source intelligence puzzle) | [assignment-1.pdf](assignments/summer-2024/assignment-1.pdf) |
| 2 — *Geo-OSINT* | Geolocation challenges: identify venues and details from reference media | [assignment-2-geo-osint.pdf](assignments/summer-2024/assignment-2-geo-osint.pdf) |

---

## Quizzes

### Fall 2024

| Quiz | Topic | File |
|------|-------|------|
| 1 | Cyber-security laws and regulations in Pakistan and their weaknesses | [quiz-1.pdf](quizzes/fall-2024/quiz-1.pdf) |
| 2 | Brute-force time analysis for a PIN space | [quiz-2.pdf](quizzes/fall-2024/quiz-2.pdf) |
| 3 | The 2019 Canva breach analysed with the Cyber Kill Chain | [quiz-3.pdf](quizzes/fall-2024/quiz-3.pdf) |

### Summer 2024

| Quiz | Topic | File |
|------|-------|------|
| 1 — *OSINT* | Video-riddle open-source-intelligence quiz | [quiz-1.pdf](quizzes/summer-2024/quiz-1.pdf) |

---

## Repository layout

```
.
├── course-handout.pdf          # outline, CLOs, weekly plan, policies
├── lectures/                   # 11 lecture decks (PDF)
├── assignments/
│   ├── fall-2024/
│   └── summer-2024/
├── quizzes/
│   ├── fall-2024/
│   └── summer-2024/
└── LICENSE
```

---

## License

The teaching materials authored for this course are released under the
[Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](LICENSE) license —
free to share and adapt for non-commercial use with attribution.

Some slides reference or adapt third-party material (e.g. figures from standard textbooks such as
Matt Bishop's *Computer Security: Art and Science* and the UC Berkeley CS161 course, and news
screenshots used for illustration). Those remain the property of their respective owners and are
included here under fair-use for education; they are **not** covered by the license above.

---

*Maintained by Ammar Hassan · [ammarhassan.me](https://ammarhassan.me)*
