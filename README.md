# DFIR-Mini-Project
# DFIR Mini Project

This project documents a small digital forensics and incident response (DFIR) lab using Kali Linux in VirtualBox. The practical activity used fictional test evidence, not real incident data.

## Lab setup

- Kali Linux 2026.2 running in VirtualBox
- 1 CPU, 2 GB RAM, and a 25 GB virtual disk
- VirtualBox network set to NAT

## Work completed

- Created separate folders for original evidence and working copies.
- Compared the SHA-256 hashes of the fictional evidence files.
- Set the case folder so only its owner can access it.
- Set up UFW to deny incoming and outgoing connections by default, with specific outgoing rules for DNS and web access.
- Turned on firewall logging and found a harmless test message in the system logs.
- Saved a backup of the UFW configuration.
- Created a VirtualBox snapshot named `Before-port-firewall-rules`. Snapshot restoration was documented but not tested.

## Project files

- `DFIR_Mini_Project_Report.docx` — the full report and commands used
- `3.png`, `4.png`, `5.png`, `7.png`, `8.png`, and `10.png` — lab evidence screenshots
- `firewall-status.png` — final firewall rules and status
- `incident-note-original.txt` and `incident-note-working.txt` — fictional evidence and its working copy
- `hash-comparison.txt` — SHA-256 comparison results
- `change-log.txt` — recorded lab changes
- `ufw-config-backup.tar.gz` — backup of the UFW configuration
