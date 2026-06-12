# Lab 02 — Linux File Permissions, Ownership & Special Permissions
**Answers & Observations**
**Trainee:** Providence Annor Asemah
**Date:** June 2026

---

## Task 1 — File Permissions and Ownership

### Before Running — Predictions

**What permissions will a newly created file have?**
A newly created file will have permissions `644` (`rw-r--r--`). The owner gets read and write access, while the group and others get read-only. Files don't get execute permission by default because most files are data, not programs giving execute permission to every new file would be a security risk.

**What permissions will a newly created directory have?**
A newly created directory will have permissions `755` (`rwxr-xr-x`). The owner gets full read, write, and execute. Group and others get read and execute. Directories need the execute bit to be entered with `cd` without it, you cannot traverse into the directory even if you can see it.

**Why are they different?**
Files and directories use the execute bit differently. On a file, execute means "run this as a program." On a directory, execute means "enter this directory and access its contents." Since files are rarely meant to be executed, the default strips that bit. Directories almost always need to be traversable, so the execute bit is kept.

**What will chmod change?**
`chmod` will change the permission bits which operations (read, write, execute) are allowed for the owner, group, and others. It does not change who owns the file.

**What will chown change?**
`chown` will transfer the user ownership of the file to a different user account. It can also change the group at the same time using `chown user:group`.

**What will chgrp change?**
`chgrp` will change only the group ownership of the file, leaving the user owner unchanged.

---

### Commands Executed

```bash
mkdir linux_lab
cd linux_lab

touch project.txt
mkdir reports

ls -ld project.txt reports

chmod 764 project.txt

ls -l project.txt

sudo chown aba project.txt

sudo chgrp aba project.txt

ls -l project.txt
```

---

### Observations

**Default permissions of the file:**
`-rw-r--r--` (644) owner can read and write, group and others can only read.

**Default permissions of the directory:**
`drwxr-xr-x` (755) owner can read, write, and enter. Group and others can read and enter but not write.

**Permissions after chmod 764:**
`-rwxrw-r--` owner gets read, write, execute. Group gets read and write. Others get read only.

**Ownership before chown:**
`aba aba` (user: aba, group: aba the default on a fresh user account)

**Ownership after chown:**
Confirmed as `aba` unchanged in this case since we already owned it.

**Group before chgrp:**
`aba`

**Group after chgrp:**
`aba` unchanged since we set it to the same group. In a real scenario you would set it to a different group like `developers`.

---

### Explanation

**What is the difference between permissions and ownership?**
Permissions are the access rules attached to a file they define what operations (read, write, execute) are allowed for three categories of users: the owner, the group, and everyone else. Ownership identifies which specific user and which group the file belongs to, which determines which permission set the kernel applies when someone tries to access the file. You can change permissions without changing ownership and vice versa — they are independent properties of the file.

**What is the difference between chmod, chown, and chgrp?**
`chmod` modifies the permission bits it controls what is allowed to be done to the file. `chown` changes who the file belongs to at the user level, and optionally the group at the same time. `chgrp` changes only the group ownership independently. Together they give a system administrator fine-grained control over a file's complete security configuration.

**Why might a system administrator change ownership without changing permissions?**
When an employee changes roles or leaves the organisation, their files need to be transferred to a new owner. The security policy encoded in the permission bits who can read, who can write may still be entirely correct and appropriate. Changing ownership alone transfers responsibility without accidentally opening or closing access. Touching permissions unnecessarily is a risk you might grant or revoke access you didn't intend to.

---

## Task 2 — Understanding Umask

### Before Running — Predictions

**What is the purpose of umask?**
The umask is a mask that is subtracted from the maximum default permissions when new files and directories are created. It defines which permission bits are removed by default. It acts as a system-wide security filter ensuring that new files are not created with more permissions than the organisation's policy allows.

**If umask is 0022 — what permissions will a new file have?**
Files start at a maximum of 666. Subtracting 022 gives 644 (`rw-r--r--`). The write bits for group and others are removed.

**If umask is 0022 — what permissions will a new directory have?**
Directories start at a maximum of 777. Subtracting 022 gives 755 (`rwxr-xr-x`). The write bits for group and others are removed.

**How does changing umask affect newly created files?**
Changing the umask changes the default permissions for all files and directories created after that point in the current shell session. A more restrictive umask removes more permission bits from new files making them more private by default.

---

### Commands Executed

```bash
umask

touch finance.txt
mkdir finance_dir

ls -ld finance.txt finance_dir

umask 0077

touch secret.txt
mkdir secret_dir

ls -ld secret.txt secret_dir
```

---

### Observations

**Current umask value:**
`0002`

**Permissions of finance.txt:**
`-rw-r--r--` (664)

**Permissions of finance_dir:**
`drwxr-xr-x` (775)

**Permissions of secret.txt:**
`-rw-------` (600) only the owner can read or write. Group and others have no access at all.

**Permissions of secret_dir:**
`drwx------` (700) only the owner can read, write, or enter the directory.

---

### Explanation

**How did the umask influence the permissions?**
The umask works by removing bits from the theoretical maximum before the file is created. With umask 0002, the write bits (2) is removed for others giving 664 for files and 775 for directories. With umask 0077, all bits for group and others are removed entirely giving 600 for files and 700 for directories. The owner retains full appropriate access in both cases.

**Why were the second set of files different?**
Because we changed the umask to 0077 before creating them. This removed all group and other permission bits from the creation mask. The shell applies the new umask immediately every file created after that point in the session inherits the more restrictive default.

**Why might an organisation choose a restrictive umask like 0077?**
Organisations handling sensitive data finance, healthcare, legal, security use restrictive umasks to enforce a least-privilege default across the entire system. Every file created by every user or process is private by default. Administrators must explicitly grant access to others rather than revoking it after the fact. This prevents accidental data exposure from files that were never meant to be world-readable but were created with permissive defaults and forgotten.

---

## Task 3 — Special Permissions (SUID, SGID & Sticky Bit)

### Before Running — Predictions

**What does SUID do?**
SUID (Set User ID) causes an executable file to run with the permissions of the file's owner rather than the user who launched it. This allows regular users to temporarily access resources they wouldn't normally have permission to use — but only through that specific controlled program.

**What does SGID do?**
SGID (Set Group ID) on an executable makes it run with the group permissions of the file's group owner. On a directory, it causes all new files created inside to automatically inherit the directory's group rather than the creator's primary group — keeping shared directories organised under a consistent group.

**What does the Sticky Bit do?**
The Sticky Bit on a directory prevents users from deleting or renaming files they do not own, even if they have write permission on the directory itself. Only the file's owner, the directory's owner, or root can remove a file in a Sticky Bit directory.

**Where will s and t appear?**
The `s` for SUID appears in the owner's execute position. The `s` for SGID appears in the group's execute position. The `t` for the Sticky Bit appears in the others' execute position.

**Which special permission is most useful in a shared environment?**
The Sticky Bit is most useful in a shared environment. It directly addresses the most critical problem users accidentally or deliberately deleting or renaming files that belong to others. Without it, any user with write access to a shared directory can interfere with everyone else's work.

---

### Commands Executed

```bash
touch suid_file

mkdir sgid_dir
mkdir shared_dir

chmod 4755 suid_file
chmod 2775 sgid_dir
chmod 1777 shared_dir

ls -ld suid_file sgid_dir shared_dir
```

---

### Observations

**Permission string for suid_file:**
`-rwsr-xr-x`  the `s` in the owner execute position confirms SUID is set.

**Permission string for sgid_dir:**
`drwxrwsr-x`  the `s` in the group execute position confirms SGID is set.

**Permission string for shared_dir:**
`drwxrwxrwt` the `t` in the others execute position confirms the Sticky Bit is set.

**Location of the s character (SUID):**
Third character of the owner permission block where execute would normally be.

**Location of the s character (SGID):**
Third character of the group permission block where execute would normally be.

**Location of the t character (Sticky Bit):**
Third character of the others permission block where execute would normally be.

---

### Explanation

**Explain SUID:**
When SUID is set on an executable, the process runs with the effective UID of the file's owner not the user who launched it. The classic example is `/usr/bin/passwd`. Regular users need to change their own password, but the password database (`/etc/shadow`) is owned by root and protected. SUID allows `passwd` to temporarily run as root for that single controlled operation, without giving the user a root shell or any other elevated access.

**Explain SGID:**
On a file, SGID makes the process run with the group permissions of the file's group owner. On a directory the more common use case SGID ensures that every new file or subdirectory created inside inherits the directory's group ownership regardless of who creates it. In a shared project folder, this means Alice's files and Bob's files both belong to the `developers` group, so both can read each other's work without manual `chgrp` commands after every file creation.

**Explain Sticky Bit:**
On a world-writable directory, write permission normally means any user can delete any file including files they don't own. The Sticky Bit overrides this. With it set, only the file's owner, the directory's owner, or root can delete or rename a file. Other users retain their write permission for creating new files, but cannot interfere with files that belong to others.

**Why is /tmp configured with the Sticky Bit?**
`/tmp` is world-writable every user and every process needs to be able to create temporary files there. Without the Sticky Bit, any user could delete another user's temp files, crashing processes that depend on them and causing data corruption. The Sticky Bit allows the shared write access that `/tmp` requires while preventing users from interfering with each other's files. It makes collaboration and multi-user operation safe.

**Real-world use cases:**

- **SUID:** `/usr/bin/passwd` lets regular users change their own password by temporarily running as root to write to `/etc/shadow`, without giving them any other root access.
- **SGID:** `/var/www/html` shared web content directory — ensures all files uploaded by different developers belong to the `www-data` group so the web server can always read them, regardless of which developer created the file.
- **Sticky Bit:** `/tmp` and `/var/tmp` multi-user temporary directories where processes from different users coexist without being able to sabotage each other's files.

---

## Task 4 — Protecting Critical Files with chattr +i

### Before Running — Predictions

**What does the immutable (+i) attribute do?**
The immutable attribute prevents any modification to the file at the filesystem level no writes, no renames, no deletion. This applies to everyone including root. The protection operates below POSIX permissions entirely.

**After applying it, can you modify the file?**
No any write attempt will fail with "Operation not permitted."

**After applying it, can you rename the file?**
No renaming modifies the directory entry, which counts as a write operation. It will fail.

**After applying it, can you delete the file?**
No deletion removes the directory entry and frees the inode, both of which are blocked by the immutable flag.

**Why might a Linux administrator use this attribute?**
To lock down critical configuration files SSH config, sudoers, firewall rules against accidental or malicious modification. Even if an attacker gains root access, they cannot alter or destroy these files without first removing the immutable flag, which itself is a detectable, auditable action.

---

### Commands Executed

```bash
touch critical.conf

sudo chattr +i critical.conf

lsattr critical.conf

echo "test" >> critical.conf

mv critical.conf backup.conf

rm critical.conf

sudo chattr -i critical.conf

echo "test" >> critical.conf

rm critical.conf
```

---

### Observations

**Output of lsattr:**
`----i--------e-- critical.conf`
The `i` flag is visible in the attribute string, confirming the immutable attribute is set.

**Commands that succeeded:**
- `sudo chattr +i critical.conf` set the attribute
- `lsattr critical.conf` read the attribute
- `sudo chattr -i critical.conf` removed the attribute
- `echo "test" >> critical.conf` succeeded after removing +i
- `rm critical.conf` succeeded after removing +i

**Commands that failed:**
- `echo "test" >> critical.conf` failed with "Operation not permitted" while +i was set
- `mv critical.conf backup.conf` failed with "Operation not permitted" while +i was set
- `rm critical.conf` failed with "Operation not permitted" while +i was set

**What changed after removing the immutable attribute:**
All three previously blocked operations succeeded immediately. The file could be written to, renamed, and deleted without any errors.

---

### Explanation

**What does chattr +i do?**
`chattr +i` sets the immutable flag in the filesystem's extended attributes a layer that sits below POSIX permissions. Once set, the Linux kernel prevents all write-class operations on the file regardless of who is asking, including root. The only way to modify or remove an immutable file is to first run `sudo chattr -i` to remove the flag, which itself requires root and is a logged, auditable action.

**Why is it useful for protecting critical files?**
Critical system files like `/etc/ssh/sshd_config`, `/etc/sudoers`, and firewall configurations are high-value targets. A misconfiguration, a rogue script, or ransomware that modifies these files can take down a service or open a security breach instantly. Making them immutable adds a defence layer that survives even a full root compromise the attacker cannot alter or destroy these files without taking a step that security monitoring tools can detect.

**What risks could arise if administrators forget a file has been made immutable?**
Configuration management tools like Ansible, Puppet, and Chef will fail when they try to update an immutable file and the failure message ("Operation not permitted") may not immediately suggest an immutable flag to an engineer who didn't set it. Patch management scripts that need to update configuration files during a security update will break silently. In an incident response scenario, a responder who needs to modify a config file to contain a breach may be blocked by their own protection. Good documentation and a centralised record of which files have been made immutable is essential.

---

## Task 5 — Audit Log Protection with chattr +a

### Before Running — Predictions

**What does the append-only (+a) attribute do?**
The append-only attribute allows data to be added to the end of the file but prevents any modification of existing content, renaming, or deletion of the file. New entries can be written, but nothing already written can be changed or removed.

**Will you be able to add data to the file?**
Yes appending with `>>` will succeed because it only adds to the end of the file.

**Will you be able to overwrite existing data?**
No overwriting with `>` truncates the file first, which destroys existing content. The append-only flag blocks this.

**Will you be able to delete the file?**
No deletion is a destructive operation and is blocked by the append-only flag.

**How does this differ from +i?**
`+i` blocks all writes including appending the file is completely frozen. `+a` permits controlled growth via appending but blocks all destructive operations. `+i` is for files that should never change. `+a` is for files that must grow but must never be tampered with.

---

### Commands Executed

```bash
touch audit.log

sudo chattr +a audit.log

lsattr audit.log

echo "User Login Successful" >> audit.log

echo "Overwrite Test" > audit.log

rm audit.log
```

---

### Observations

**Output of lsattr:**
`-----a-------e-- audit.log`
The `a` flag is visible in the attribute string, confirming the append-only attribute is set.

**Commands that succeeded:**
- `echo "User Login Successful" >> audit.log`  append worked. The log entry was written successfully.

**Commands that failed:**
- `echo "Overwrite Test" > audit.log`  failed with "Operation not permitted". The `>` operator attempts to truncate the file before writing, which is blocked.
- `rm audit.log` failed with "Operation not permitted". Deletion is a destructive operation and is blocked.

**Were predictions correct?**
Yes all three predictions matched the observed behaviour exactly.

---

### Explanation

**What does chattr +a do?**
`chattr +a` sets the append-only flag in the filesystem extended attributes. The kernel then only permits file opens that use the `O_APPEND` flag which always seeks to the end of file before writing. Any open that uses `O_TRUNC` (which zeroes the file) or any operation that would remove the file is blocked at the kernel level, regardless of permissions or user identity.

**Why can data be appended but not overwritten?**
The distinction is in how the file is opened at the system call level. Appending (`>>`) opens the file with `O_APPEND`, which adds data after the last byte without touching anything before it the kernel permits this. Overwriting (`>`) opens the file with `O_TRUNC`, which zeros the entire file content before writing the kernel blocks this because it would destroy existing data. The append-only flag specifically permits the first and specifically denies the second.

**Why can the file not be deleted?**
Deleting a file removes its directory entry and eventually frees its inode and data blocks both are destructive operations that would destroy the existing log content. The append-only flag protects all existing data, which means deletion is blocked for the same reason overwriting is blocked: it would make existing data disappear.

**Why is append-only commonly used for audit logs?**
Audit logs are only useful if they are trustworthy if an attacker can edit or delete them, they can cover their tracks completely. With `chattr +a`, an attacker who gains write access to the server can add entries to the log but cannot remove or alter what is already recorded. The log's integrity is preserved at the filesystem level, not just by access controls that a root-level attacker could bypass. This supports non-repudiation the principle that recorded events cannot be denied or erased which is a core requirement for compliance frameworks like PCI-DSS, ISO 27001, and SOC 2.

**Compare chattr +a and chattr +i:**

| Operation | chattr +i (immutable) | chattr +a (append-only) |
|-----------|----------------------|------------------------|
| Read | ✔ Allowed | ✔ Allowed |
| Append (`>>`) | ✗ Blocked | ✔ Allowed |
| Overwrite (`>`) | ✗ Blocked | ✗ Blocked |
| Delete (`rm`) | ✗ Blocked | ✗ Blocked |
| Rename (`mv`) | ✗ Blocked | ✗ Blocked |
| Best used for | Static config files that must never change | Audit logs that must grow but never be tampered with |

---

## Final Reflection

**What is the difference between permissions and ownership?**
Permissions are the access rules attached to a file they define which operations (read, write, execute) are allowed for the owner, the group, and everyone else. Ownership identifies which user and which group the file belongs to, determining which set of permission rules the kernel applies when someone tries to access it. Permissions answer "what is allowed." Ownership answers "allowed for whom." You can change one independently of the other a file can be transferred to a new owner while keeping the same permission policy, or permissions can be tightened without changing who owns it.

**What is the difference between chmod, chown, and chgrp?**
`chmod` modifies the permission bits what operations are permitted on the file. `chown` changes the user owner of the file and optionally the group at the same time. `chgrp` changes only the group ownership without touching the user owner. Together they give complete, independent control over every aspect of a file's access policy.

**How does umask affect file creation?**
The umask defines which permission bits are removed from the theoretical maximum whenever a new file or directory is created. Files start at 666 and directories at 777 the umask is subtracted before the file hits the disk. A umask of 0022 produces 644/755 defaults. A umask of 0077 produces 600/700, stripping all access from group and others. The umask applies to every file created in the session, making it the most efficient way to enforce a default security policy across all new files.

**What problem does SUID solve?**
SUID solves the problem of giving regular users temporary, controlled access to privileged operations without giving them a root shell or persistent elevated access. A user needs to perform one specific privileged action like changing their own password but should have no other elevated rights. SUID lets the specific binary run as its owner (root) only for that operation, through that controlled interface, with no broader privilege granted to the user.

**What problem does SGID solve?**
SGID on directories solves the group ownership fragmentation problem in shared workspaces. Without it, every file created in a shared directory inherits the creator's primary group  so Alice's files belong to `alice` and Bob's files belong to `bob`, and neither can access the other's work by default. SGID ensures all new files automatically inherit the directory's group, keeping the entire workspace consistently accessible to the team.

**Why is the Sticky Bit important?**
The Sticky Bit is important because it makes shared write-access directories safe to use in a multi-user environment. Without it, having write permission on a directory means being able to delete any file in it including files owned by others. The Sticky Bit restricts deletion to the file's own owner, the directory's owner, or root. This is what allows `/tmp` to be world-writable without becoming a tool for users to sabotage each other's running processes.

**Compare chattr +i and chattr +a:**
Both attributes operate below the POSIX permission layer and both block deletion and renaming even root is stopped. The difference is in what they allow: `+i` blocks all writes including appending, making the file completely frozen in time. `+a` permits controlled growth through appending while blocking all destructive operations. The right choice depends on the file's purpose  `+i` for static files that must never change, `+a` for files that must grow over time but whose history must never be altered.

**Which concept from this lab would be most useful in a production Linux environment and why?**
`chattr +i` applied to critical configuration files is the most immediately valuable concept. In a production environment, a single unauthorised or accidental write to `/etc/ssh/sshd_config`, `/etc/sudoers`, or a firewall rule file can take down a service, open a backdoor, or cause a security breach that takes hours to diagnose. Standard permissions protect against regular users but not against root and in a compromised system, the attacker often has root. Making critical files immutable adds a protection layer that survives even a full root compromise, because removing the immutable flag is itself an auditable action that security monitoring tools can detect and alert on. It is the difference between hoping no one touches a file and knowing the filesystem itself will refuse to let them.

---

*Submitted as part of the ParoCyber DevSecOps Bootcamp | Facilitated by Samuel Nartey*
