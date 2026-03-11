# 🧪 Magnet AXIOM Forensics — Windows Artifact Investigation

> **Summary:** Completed a forensic investigation using **Magnet AXIOM** to analyze a Windows system image. The analysis involved examining system artifacts, user activity, installed applications, communication artifacts, external storage devices, and deleted files to reconstruct system activity.

---

## 🎯 Objectives

- Analyze a forensic disk image using **Magnet AXIOM**
- Identify **Windows system configuration artifacts**
- Review **user accounts and login activity**
- Examine **installed applications**
- Investigate **email communication artifacts**
- Identify **external storage device connections**
- Analyze **network drive artifacts**
- Examine **file system metadata and timestamps**
- Review **deleted file artifacts**

---

## 🛠 Environment

- **Forensic Tool:** Magnet AXIOM
- **Evidence Type:** Windows forensic disk image
- **File System:** NTFS

---

## 🚀 Workflow

### 1) Case Creation

- A new forensic case was created in **AXIOM Process** to organize the investigation and store parsed artifact results.
- Case configuration included:
  - Case name
  - Evidence location
  - Output directory

### 2) Evidence Acquisition & Verification
- The provided forensic image was added to the case and verified to ensure evidence integrity.
- Hash verification was reviewed within AXIOM. Verification ensured the MD5 and SHA1 hashes matched, confirming the image had not been altered.

### 3) Evidence Processing
- AXIOM artifact processing was configured to parse Windows artifacts from the disk image.
- Artifact categories processed included:
  - Operating system information
  - User accounts
  - Installed applications
  - Email artifacts
  - Network artifacts
  - Removable devices
  - File system artifacts

### 4) System Information Analysis
- System configuration artifacts were reviewed to identify operating system details and system metadata.
- Artifacts analyzed included:
  - OS version
  - Installation date
  - System configuration details

### 5) User Account Investigation
- User account artifacts were examined to identify accounts present on the system and associated login activity.
- Artifacts reviewed included:
  - System user profiles
  - Account creation timestamps
  - Login activity records

### 6) Installed Application Review
- Installed software artifacts were analyzed to identify applications present on the system and determine installation timelines.
- Artifacts included:
  - Application names
  - Installation timestamps
  - Program versions

### 7) Email Artifact Analysis
- Communication artifacts were examined to determine which email applications were used on the system.
- Artifacts reviewed included:
  - Email client usage
  - Mailbox storage artifacts
  - Associated communication records

### 8) External Device Analysis
- Artifacts related to removable media were examined to identify external storage devices connected to the system.
- Artifacts reviewed included:
  - Device vendor information
  - Serial numbers
  - Device connection timestamps

### 9) Network Artifact Examination
- Network artifacts were analyzed to identify connections to shared network drives and associated IP addresses.
- Artifacts reviewed included:
  - Shared network drives
  - Network connection records
  - IP address references

### 10) File System Artifact Analysis
- NTFS metadata was examined to analyze file activity and timestamps.
- Artifacts reviewed included:
  - File creation timestamps
  - File modification timestamps
  - File access timestamps

### 11) Desktop File Investigation
- User desktop directories were examined to identify documents created or accessed by the user. Relevant document artifacts and metadata were reviewed.

### 12) Recycle Bin Examination
- Deleted files were analyzed through Windows Recycle Bin artifacts.
- Artifacts reviewed included:
  - Deleted file names
  - Original file paths
  - Deletion timestamps

---

## 🧠 Skills Demonstrated
- Digital Forensics Investigation
- Magnet AXIOM Artifact Analysis
- Windows System Artifact Examination
- NTFS File System Analysis
- Email Artifact Investigation
- Removable Device Forensics
- Network Artifact Analysis
- Deleted File Analysis

  
