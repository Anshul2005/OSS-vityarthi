OSS Audit — Linux Kernel
Open Source Software | VIT Bhopal | NGMC Course

Project Details
Student Name: Anshul
Registration Number: 24BCY10324
Chosen Software: Linux Kernel
License: GNU General Public License v2 (GPL v2)

About This Project
This repository contains five shell scripts developed as part of the Open Source Audit Capstone Project for the OSS NGMC course at VIT Bhopal.

The project focuses on the Linux Kernel, the core component of the Linux operating system, and demonstrates practical Linux shell scripting skills aligned with open-source principles such as transparency, collaboration, and freedom.

Repository Structure
oss-audit-24BCY10324/
├── script1_system_identity.sh
├── script2_package_inspector.sh
├── script3_disk_permission_auditor.sh
├── script4_log_analyzer.sh
├── script5_manifesto_generator.sh
└── README.txt

Environment Requirements
- OS: Linux (Ubuntu 22.04 / 24.04 recommended) or WSL2
- Shell: Bash
- Dependencies: coreutils, util-linux, dpkg
(No additional installation required)

Setup Instructions
1. Clone the repository:
   git clone https://github.com/divyaxnsh/oss-linux.git
   cd oss-linux

2. Make scripts executable:
   chmod +x script1_system_identity.sh
   chmod +x script2_package_inspector.sh
   chmod +x script3_disk_permission_auditor.sh
   chmod +x script4_log_analyzer.sh
   chmod +x script5_manifesto_generator.sh

How to Run Scripts

Script 1: System Identity Report
Command:
   ./script1_system_identity.sh
Output:
   Displays system information like OS, kernel, user, uptime, and license.

Script 2: FOSS Package Inspector
Command:
   ./script2_package_inspector.sh
Output:
   Shows package installation status, version, and philosophy notes.

Script 3: Disk and Permission Auditor
Command:
   ./script3_disk_permission_auditor.sh
Output:
   Displays directory permissions, ownership, and size.

Script 4: Log File Analyzer
Commands:
   ./script4_log_analyzer.sh /var/log/dpkg.log
   ./script4_log_analyzer.sh /var/log/dpkg.log install
   ./script4_log_analyzer.sh /var/log/auth.log sudo
Output:
   Counts keyword matches and shows last 5 matching lines.

Script 5: Open Source Manifesto Generator
Command:
   ./script5_manifesto_generator.sh
Output:
   Generates manifesto_[username].txt file with user-defined philosophy.

Shell Concepts Used
Script 1: Variables, command substitution, echo
Script 2: for loop, if-else, case, dpkg, awk
Script 3: arrays, loops, ls, du, awk
Script 4: while loop, conditionals, grep, tail
Script 5: read input, file writing, date

Notes
- Tested on Ubuntu 22.04 (WSL2)
- Script 4 works best with dpkg.log or auth.log
- Script 3 may show limited data due to permissions

Conclusion
This project demonstrates how the Linux Kernel enables system-level interaction using shell scripting and highlights the importance of open-source software in real-world computing.
