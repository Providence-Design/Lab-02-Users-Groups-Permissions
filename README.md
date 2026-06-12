# 🛡️ Lab 02 — Linux File Permissions, Ownership & Special Permissions

**ParoCyber DevSecOps Bootcamp | CypherCore Systems**
**Trainee:** Providence Annor Asemah
**Date:** June 2026

---

## What This Is

This repository contains my documented submission for **Lab 02 — Users, Groups & Permissions**, part of the ParoCyber DevSecOps Bootcamp facilitated by Samuel Nartey.

The lab tests understanding of Linux file permissions from the ground up not just how to run commands, but why each one exists and what happens at the filesystem level when you do.

---

## What I Learned

This lab covers five layers of Linux file security:

1. **File permissions and ownership**  the difference between what a file allows and who it belongs to
2. **umask** the invisible filter that shapes every file's default permissions at creation
3. **Special permissions** SUID, SGID, and the Sticky Bit, and why shared environments need them
4. **chattr +i** immutable files that even root cannot delete
5. **chattr +a** append-only files that protect audit log integrity

The moment that changed my thinking: running `sudo chattr +i critical.conf` and then watching `sudo rm critical.conf` fail. Root. Cannot. Delete. It. That's not permissions — that's the filesystem itself enforcing the rule.

---

## Repository Structure

```
linux-permissions-lab/
├── answers.md          ← Full written answers for all five tasks + final reflection
├── screenshots/        ← Terminal screenshots for every task
│   ├── task1_permissions.png
│   ├── task2_umask.png
│   ├── task3_special.png
│   ├── task4_chattr_i.png
│   └── task5_chattr_a.png
└── README.md
```

---

## Tasks Covered

| Task | Topic | Key Commands |
|------|-------|-------------|
| Task 1 | File Permissions & Ownership | `chmod`, `chown`, `chgrp`, `ls -l` |
| Task 2 | Understanding Umask | `umask`, `touch`, `mkdir` |
| Task 3 | Special Permissions | `chmod 4755`, `chmod 2775`, `chmod 1777` |
| Task 4 | Immutable Files | `chattr +i`, `chattr -i`, `lsattr` |
| Task 5 | Append-Only Files | `chattr +a`, `lsattr` |

---

## Key Concepts in Plain English

**Permissions vs Ownership**
Permissions are the rules who can read, write, or execute. Ownership is who the file belongs to which determines which set of rules applies to you when you access it.

**umask**
Every new file starts at a maximum (666 for files, 777 for directories). The umask subtracts bits before the file hits the disk. A umask of 0077 means only the owner gets any access — group and others get nothing by default.

**SUID, SGID, Sticky Bit**
Three special bits that handle scenarios standard permissions can't. SUID lets a program run as its owner temporarily. SGID keeps shared directories organised by group. The Sticky Bit stops users from deleting each other's files in shared spaces.

**chattr +i vs chattr +a**
Both operate below the POSIX permission layer even root is blocked. `+i` freezes a file completely. `+a` allows the file to grow but never shrink or be deleted. Use `+i` for config files, `+a` for audit logs.

---

## How to Reproduce

All commands require a Linux environment. Run on Ubuntu 24.04 LTS:

```bash
# Task 1
mkdir linux_lab && cd linux_lab
touch project.txt && mkdir reports
ls -ld project.txt reports
chmod 764 project.txt
sudo chown $USER project.txt
sudo chgrp $USER project.txt
ls -l project.txt

# Task 2
umask
touch finance.txt && mkdir finance_dir
ls -ld finance.txt finance_dir
umask 0077
touch secret.txt && mkdir secret_dir
ls -ld secret.txt secret_dir

# Task 3
touch suid_file && mkdir sgid_dir shared_dir
chmod 4755 suid_file
chmod 2775 sgid_dir
chmod 1777 shared_dir
ls -ld suid_file sgid_dir shared_dir

# Task 4
touch critical.conf
sudo chattr +i critical.conf
lsattr critical.conf
echo "test" >> critical.conf   # will fail
rm critical.conf               # will fail
sudo chattr -i critical.conf

# Task 5
touch audit.log
sudo chattr +a audit.log
lsattr audit.log
echo "User Login Successful" >> audit.log   # will succeed
echo "Overwrite Test" > audit.log           # will fail
rm audit.log                                # will fail
```

---

## About the Bootcamp

This lab is part of the DevSecOps training organised by **@ParoCyber** and facilitated by **Samuel Nartey**.

> *"A Linux administrator's value is not measured by the commands they memorise, but by their ability to predict, investigate, and explain system behaviour."*
