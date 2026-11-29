# Windows Fundamentals 3 (TryHackMe)

**Objective:** Understand the built-in security and recovery tools of Windows.

**Key concepts:** Windows Security, firewall network profiles, BitLocker and TPM, Volume Shadow Copy (VSS).

**Tools:** Windows Security, Windows Update, System Protection.

**What I did:**
- Checked the update history. The VM had no internet access, so there were no new updates.
- Ran virus and threat scans and managed exclusions.
- Reviewed the firewall network profiles and the app and browser control settings.
- Created a backup using a shadow copy.

**What I learned:** TPM is a chip that provides hardware-based security, and it works with BitLocker to encrypt and protect data. Shadow copies only work if System Protection is turned on.

**Where it helps:** Help Desk (updates, backups, security settings) and SOC Tier 1 (understanding endpoint protection).

![Windows Security overview](images/windows-security.png)

**Room:** https://tryhackme.com/room/windowsfundamentals3xzx
