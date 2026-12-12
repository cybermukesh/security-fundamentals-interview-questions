# Security Fundamentals Interview Questions

Networking, operating systems, cryptography, core security concepts, privacy and the HR round, for freshers and entry-level roles.

**77 questions with concise, interview-ready answers.** Written by Mukesh Kumar Rao (CyberMukesh), Lead Security Consultant.

[Free video course](https://www.youtube.com/playlist?list=PLEKdJAcYM9vg) · [All question banks](https://github.com/cybermukesh/cyber-security-interview-questions) · [Official links](https://links.cybermukesh.com)

---

## Contents

1. [How to Crack a Cyber Security Interview](#how-to-crack-a-cyber-security-interview)
2. [Job Roles + Password Attacks](#job-roles--password-attacks)
3. [Network Security](#network-security)
4. [Operating System Security](#operating-system-security)
5. [Cryptography](#cryptography)
6. [Security Fundamentals](#security-fundamentals)
7. [Security vs Privacy](#security-vs-privacy)
8. [HR / Behavioural](#hr--behavioural)
9. [Additional Fundamentals Questions](#additional-fundamentals-questions)

---

## How to Crack a Cyber Security Interview

Video lesson: https://youtu.be/Zu2PtYDF1gk

**1. Tell me about yourself.**

60 seconds: background → what you've practised hands-on (labs, CTFs, projects) → why this role.

**2. Why cyber security?**

Give a real trigger (a breach you studied, a lab you built), not "it pays well".

**3. What's the difference between a SOC analyst and a pentester?**

SOC detects and responds to attacks; a pentester simulates attacks to find weaknesses first.

**4. How do you stay updated?**

Name a routine: daily threat news, CVE feeds, weekly lab practice, writing notes.

**5. What have you built or broken recently?**

Always have one home-lab story ready.

**6. What's your weakest area?**

Name it honestly, plus the plan you're following to fix it.

**7. Do you have certifications?**

Certifications help; hands-on proof (a GitHub repo, write-ups) helps more.

**8. Where do you see yourself in 3 years?**

A specialisation path: SOC L1 → L2 → detection engineer, or pentester → red teamer.

---

## Job Roles + Password Attacks

Video lesson: https://youtu.be/IJAr0SKtNp8

**9. Name common cyber security roles.**

SOC analyst, incident responder, pentester, red teamer, cloud security engineer, GRC analyst, AppSec engineer, threat hunter.

**10. What is network security?**

The controls that protect the confidentiality, integrity and availability of data in transit and of network resources.

**11. What is a brute-force attack?**

Trying every possible password until one works.

**12. Dictionary attack vs brute force?**

A dictionary attack tries a list of likely passwords; brute force tries every combination.

**13. What is credential stuffing?**

Reusing username/password pairs leaked from one site to log in to other sites.

**14. What is password spraying?**

One common password tried against many accounts, to avoid lockouts.

**15. How do you defend against password attacks?**

MFA, rate limiting, lockout, breached-password checks, long passphrases.

**16. What is a rainbow table, and how does salting stop it?**

Precomputed hash→password lookups. A unique salt per password makes precomputed tables useless.

**17. What is encryption in simple terms?**

Turning readable data into unreadable data that only someone holding the key can reverse.

---

## Network Security

Video lesson: https://youtu.be/uQWs68jInhw

**18. Why is public Wi-Fi risky?**

Traffic can be sniffed, and fake hotspots (evil twins) can intercept logins.

**19. How does a VPN protect you?**

It encrypts traffic between you and the VPN server, which hides it from the local network.

**20. What does a firewall do?**

It allows or blocks traffic based on rules (IP, port, protocol, application).

**21. Stateful vs stateless firewall?**

A stateful firewall tracks connections; a stateless one checks each packet on its own.

**22. What is a DDoS attack?**

Flooding a target from many machines so real users can't reach it.

**23. IDS vs IPS?**

An IDS detects and alerts; an IPS sits inline and blocks.

**24. TCP vs UDP?**

TCP is connection-based and reliable (handshake, retransmission); UDP is connectionless and fast.

**25. Explain the TCP 3-way handshake.**

SYN → SYN-ACK → ACK.

**26. What is ARP spoofing?**

Sending fake ARP replies to sit between two hosts (man-in-the-middle).

**27. What is DNS spoofing/poisoning?**

Corrupting DNS answers to send users to a malicious IP.

**28. Common ports?**

22 SSH, 25 SMTP, 53 DNS, 80 HTTP, 443 HTTPS, 445 SMB, 3389 RDP, 3306 MySQL.

**29. What is network segmentation?**

Splitting a network into zones so one compromise can't spread everywhere.

---

## Operating System Security

Video lesson: https://youtu.be/yVPkTmYZefY

**30. Why do patches matter?**

Most breaches exploit known, already-fixed vulnerabilities.

**31. What is authentication in an OS?**

Proving identity (password, key, biometrics) before you get access.

**32. Authentication vs authorization?**

Authentication is who you are; authorization is what you're allowed to do.

**33. Why should you not run as root/admin?**

Any malware or mistake then runs with full system power. Use least privilege.

**34. What is malware? Name the types.**

Malicious software: virus, worm, trojan, ransomware, spyware, rootkit.

**35. Virus vs worm?**

A virus needs a host file or a user action; a worm spreads by itself.

**36. How do you remove malware?**

Isolate → identify → kill and remove → patch the entry point → restore from a clean backup if needed.

**37. What is privilege escalation?**

Gaining higher permissions than you were given (for example user → root).

**38. Linux file permissions (rwx, 755)?**

Owner/group/others; 7=rwx, 5=r-x.

**39. What is hardening?**

Removing unused services, enforcing strong configuration, patching, logging, least privilege.

---

## Cryptography

Video lesson: https://youtu.be/verz3_0Zz9g

**40. Plaintext, ciphertext, key?**

Readable data, encrypted data, and the secret that transforms one into the other.

**41. Symmetric vs asymmetric encryption?**

Symmetric uses one shared key (AES); asymmetric uses a public/private key pair (RSA, ECC).

**42. Public key vs private key?**

The public key is shared freely to encrypt or verify; the private key is kept secret to decrypt or sign.

**43. Why does key length matter?**

Longer keys mean far more possibilities, so brute force becomes infeasible.

**44. Hashing vs encryption?**

Hashing is one-way (integrity, password storage); encryption is reversible with a key.

**45. What is a digital signature?**

A hash signed with a private key. It proves who sent the data and that it wasn't changed.

**46. How does HTTPS work (short)?**

A TLS handshake agrees on keys using asymmetric crypto, then data flows with fast symmetric encryption.

**47. Encoding vs encryption?**

Encoding (Base64) is not security; anyone can reverse it.

**48. What is a certificate authority?**

A trusted party that signs certificates linking a domain to its public key.

**49. Which hashing algorithms should you use for passwords?**

bcrypt, scrypt or Argon2. Never plain MD5 or SHA-1.

---

## Security Fundamentals

Video lesson: https://youtu.be/pD90Afv2xOM

**50. What is the CIA triad?**

Confidentiality, integrity, availability.

**51. Give an attack on each.**

Data leak (C), tampering (I), DDoS (A).

**52. What is defense in depth?**

Layered controls, so one failure doesn't mean a breach.

**53. What is MFA, and why use it?**

Two or more factors (know, have, are). It stops most stolen-password attacks.

**54. Threat vs vulnerability vs risk?**

Threat = who or what can harm; vulnerability = the weakness; risk = likelihood × impact.

**55. What is zero trust?**

Never trust by default; verify every user, device and request.

**56. What is social engineering?**

Manipulating people instead of systems: phishing, pretexting, tailgating.

**57. Why does security awareness training matter?**

People are the most targeted entry point.

**58. What is least privilege?**

Give only the access a task needs, for only as long as it's needed.

---

## Security vs Privacy

Video lesson: https://youtu.be/iWWeFqyTWQk

**59. Security vs privacy?**

Security protects data from attacks; privacy is about how personal data is collected, used and shared.

**60. What is PII?**

Information that identifies a person: name, phone, ID numbers, address, biometrics.

**61. How do you protect PII?**

Minimise it, encrypt it, restrict access, mask it in logs, set retention limits.

**62. How do cookies affect privacy?**

Third-party cookies track users across sites.

**63. What should secure cookie flags be?**

`Secure`, `HttpOnly`, `SameSite`.

**64. What is data classification?**

Labelling data (public, internal, confidential, restricted) so controls match its sensitivity.

**65. What is data masking vs tokenization?**

Masking hides parts of a value; tokenization replaces it with a meaningless token.

**66. What is a data breach notification?**

The legal duty to tell regulators or users after personal data is exposed.

---

## HR / Behavioural

**67. Tell me about a time you made a mistake.**

Own it, say what you did to fix it, and what changed afterwards.

**68. How do you explain a technical risk to management?**

Business impact, likelihood, cost to fix, in plain language.

**69. Why should we hire you?**

Hands-on proof + willingness to learn + how you'll add value from day one.

---

## Additional Fundamentals Questions

**70. What is a hash collision?**

Two different inputs giving the same hash. It breaks integrity guarantees, which is why MD5 and SHA-1 are retired.

**71. What is a man-in-the-middle attack?**

An attacker secretly relays or alters traffic between two parties. TLS and certificate validation prevent it.

**72. What is the difference between a policy, a standard and a procedure?**

Policy states the goal, a standard sets the required rule, a procedure lists the steps to follow.

**73. What is risk management in simple terms?**

Identify risks, assess likelihood and impact, then accept, reduce, transfer or avoid them.

**74. What is a zero-day?**

A vulnerability exploited before a patch exists or before the vendor knows about it.

**75. What is patch management?**

A process to find, test, prioritise and deploy updates across systems, tracking what remains unpatched.

**76. What is a VLAN?**

A logical network segment on the same physical switch, used to separate traffic groups.

**77. What is NAT?**

Network Address Translation maps private internal addresses to a public address for internet access.

---

## How to Use This Repository

1. Read the question and answer it out loud before reading the answer.
2. Keep answers short: definition, one example, one defence.
3. Back every answer with something you have practised in a lab.
4. Watch the linked video lesson for the full explanation.

## Related Repositories

- [Cyber Security Interview Questions (index)](https://github.com/cybermukesh/cyber-security-interview-questions)
- [Penetration Testing Interview Questions](https://github.com/cybermukesh/penetration-testing-interview-questions)
- [Cloud Security Interview Questions](https://github.com/cybermukesh/cloud-security-interview-questions)
- [SOC Analyst Interview Questions](https://github.com/cybermukesh/soc-analyst-interview-questions)
- [AI Security Interview Questions](https://github.com/cybermukesh/ai-security-interview-questions)

## About the Author

Mukesh Kumar Rao (CyberMukesh) is a Lead Security Consultant working across red teaming, SOC architecture and cloud security, and has trained more than 100,000 students.

- YouTube course: https://www.youtube.com/playlist?list=PLEKdJAcYM9vg
- Official links: https://links.cybermukesh.com

> Official notice: all resources here are free. I never ask for payment through DMs, WhatsApp or calls. If anyone does so in my name, it is a scam.

## License

Content is free to read and share with credit to Mukesh Kumar Rao (CyberMukesh). Please do not republish it for sale.
