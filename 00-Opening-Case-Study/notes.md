# 🗂️ Opening Case Study: Case File — 02-B (Digital Forensics Lab)

![TryHackMe](https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber%202026-212c42?style=for-the-badge&logo=tryhackme&logoColor=white)
![Stage](https://img.shields.io/badge/Stage-00%20%7C%20Opening%20Briefing-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Clues%20Recovered-5%2F5-brightgreen?style=for-the-badge)
![Case File 02-B Banner](../case-file-02b-banner.png)


## 📌 Room Summary
This introductory module launches the **Advent of Cyber 2026** storyline inside the **Digital Forensics Lab** (`Case File — 02-B`). Five recovered breach artifacts arrive via email, requiring proper hardware selection for decryption/analysis, clue extraction for the Evidence Board, and rapid IoT network containment after the primary laptop fails.

---

## 🔍 Evidence Board (5/5 Clues Recovered)

| Clue # | Indicator | Forensic Objective | Status |
| :--- | :--- | :--- | :---: |
| **01** | **Attack Started** | Establish initial compromise timestamp | ✅ Recovered |
| **02** | **IP Address** | Identify threat actor network origin | ✅ Recovered |
| **03** | **Alias** | Uncover attacker handle / identity | ✅ Recovered |
| **04** | **Geolocation** | Trace physical/regional origin | ✅ Recovered |
| **05** | **Device Serial Number** | Match hardware serial linked to the breach | ✅ Recovered |

---

## 🖥️ Hardware Triage & IoT Containment

### Evidence Processing Systems
* **Laptop:** Email triage and general office file inspection.
* **Mobile:** QR code scanning and quick field checks.
* **Desktop:** Rebuilding and inspecting recovered image files.
* **Workstation:** High-load processing and demanding evidence analysis.
* **Server:** Shared file storage and network record inspection.

### Emergency IoT Isolation
When the primary laptop sustained sudden damage at the end of the investigation, all network-connected IoT endpoints were disconnected to prevent attacker persistence or lateral movement:
* 🔌 **Thermostat** — Disconnected (Smart networked climate controller)
* 🔌 **Printer** — Disconnected (Shared network office peripheral)
* 🔌 **Smart Speaker** — Disconnected (Cloud-connected voice device)
* ⚪ **Digital Clock & Coffee Machine** — Left untouched (Standalone single-purpose appliances)
