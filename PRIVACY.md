# Privacy Policy — Micco (NBX Projects)

**Last updated:** December 2026  
**Organization:** NBX Projects  
**Official Web Policy (pt-BR):** https://www.micco.app.br/privacidade/  
**Project Repository:** https://github.com/NBX-Projects/Micco

---

## 1. Overview
Micco is a real-time communication platform developed and operated by **NBX Projects**, built with privacy, data sovereignty, and security in mind. This Privacy Policy explains how personal and operational data is handled when using official Micco services (`micco.app.br`) or self-hosted instances.

---

## 2. Information We Collect
- **Account Information:** Email address, username, password (salted and hashed via `bcrypt`), optional TOTP two-factor authentication secrets (encrypted at rest), phone number (used strictly for account recovery, security, and critical notices — never for advertising), and birth date (for minimum age verification). Email, phone number, and birth date are never exposed publicly to other users.
- **Profile & Content:** Profile details (display name, avatar, banner, bio, custom status), chat messages, direct messages, uploaded images, server hubs, events, and moderation reports.
- **Real-Time Voice, Video & Screen Sharing:** Voice, camera video (via LiveKit SFU), and screen sharing streams are transmitted in real time. **We do not record, store, or monitor audio or video streams.**
- **Audit & Connection Logs:** Technical device/connection metadata, IP addresses, user agents, and security/moderation audit events.
- **Usage Analytics (Microsoft Clarity):** On the official landing page, Web app, and mobile apps, we use **Microsoft Clarity** to understand product usage and diagnose UI/stability issues. Self-hosted instances controlled by third parties do not send analytics to NBX Projects.

---

## 3. Data Sharing & Sovereignty
- **Service Providers:** We share only the minimum data required with infrastructure providers that help operate the official service (hosting, image storage, transactional email delivery, and usage analytics). Some providers may process data outside Brazil.
- **No Ad Monetization:** We do not sell, rent, or monetize personal user data, nor use your content for advertising.
- **Legal Compliance:** Data may be disclosed to competent authorities only when strictly required by law.
- **Self-Hosting:** Organizations and users hosting their own Micco backend and database retain full data sovereignty; no data is transmitted to NBX Projects.

---

## 4. Data Retention & LGPD Lifecycle
- **Active Accounts:** Account and profile data are retained while your account remains active.
- **Account Deletion (30-Day Grace Period):** When you request account deletion, your account is deactivated for **30 days** (allowing recovery if you change your mind) and then permanently deleted along with associated profile media and sessions. Messages previously sent in servers remain in channel conversations without being linked to your deleted account.
- **Server Audit Logs:** Retained for **90 days** and automatically purged.
- **Authentication & Access Audit Logs:** Security and access records (`AUTH` / `USER` audit logs) are retained for **6 months** for fraud prevention, abuse investigation, and legal compliance, after which they are automatically purged.

---

## 5. Age Requirement
Micco is intended strictly for users **18 years of age or older**. If we become aware that an account belongs to someone under 18, the account is terminated.

---

## 6. Security & Open Source Integrity
- Official connections are encrypted in transit (HTTPS/WSS/DTLS-SRTP), and accounts support optional TOTP two-factor authentication and per-device session management/revocation.
- Client and backend builds are executed via public GitHub Actions pipelines to ensure transparency and software integrity.

---

## 7. Your Rights (LGPD) & Contact
Under applicable data protection laws (including Brazil's **LGPD — Lei nº 13.709/2018**), you may request access, correction, portability/copy, or deletion of your personal data. Most account controls and deletion requests are available directly inside the Micco app.

For privacy inquiries, LGPD data-subject requests, or DPO/controller contact with **NBX Projects**:
- **GitHub Issues (Public / Non-sensitive):** https://github.com/NBX-Projects/Micco/issues
- **GitHub Discussions:** https://github.com/NBX-Projects/Micco/discussions
- **Official Privacy Page:** https://www.micco.app.br/privacidade/
