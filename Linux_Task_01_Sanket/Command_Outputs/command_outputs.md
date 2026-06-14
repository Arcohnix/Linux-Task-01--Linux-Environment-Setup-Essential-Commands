# Linux Task 01 — Command Outputs

> Environment: Kali Linux (ARM64), kernel 6.3.0-kali1-arm64
> User: `kali` | Hostname: `kali`

---

## Part B — Basic Navigation Commands

### `pwd` — Print Working Directory
Shows the absolute path of the directory you are currently in.
```
/home/kali
```

### `ls` — List
Lists files and directories in the current location.
```
Desktop  Documents  Downloads  Music  Pictures  Public  Templates  Videos
```

### `ls -la` — List (long, all)
Long listing including hidden files (dotfiles), permissions, owner, group, size, and modification time.
```
total 144
drwx------ 15 kali kali  4096 Jun 13 22:02 .
drwxr-xr-x  3 root root  4096 Oct 20  2023 ..
-rw-------  1 kali kali     0 Oct 20  2023 .ICEauthority
-rw-------  1 kali kali    49 Jun 13 22:02 .Xauthority
-rw-r--r--  1 kali kali   220 Oct 20  2023 .bash_logout
-rw-r--r--  1 kali kali  5551 Oct 20  2023 .bashrc
-rw-r--r--  1 kali kali  3526 Oct 20  2023 .bashrc.original
drwxr-xr-x  8 kali kali  4096 Oct 20  2023 .cache
drwxr-xr-x 13 kali kali  4096 Oct 20  2023 .config
...
drwxr-xr-x  2 kali kali  4096 Oct 20  2023 Desktop
drwxr-xr-x  2 kali kali  4096 Oct 20  2023 Documents
drwxr-xr-x  2 kali kali  4096 Oct 20  2023 Downloads
drwxr-xr-x  2 kali kali  4096 Oct 20  2023 Music
drwxr-xr-x  2 kali kali  4096 Oct 20  2023 Pictures
drwxr-xr-x  2 kali kali  4096 Oct 20  2023 Public
drwxr-xr-x  2 kali kali  4096 Oct 20  2023 Templates
drwxr-xr-x  2 kali kali  4096 Oct 20  2023 Videos
```

### `cd` — Change Directory
Moves between directories. `cd -` switches to the previous directory; `cd ~` goes to home.
```
~
```

### `clear` — Clear terminal
Clears the terminal screen (scrollback remains accessible).

### `history` — Command history
Shows the list of previously executed commands.
```
    1  sudo apt upgrade
    2  pwd ls ls -la cd ~ history whoami hostname
    3  clear
    4  pwd
    5  ls
    6  ls -la
    7  cd -
```

### `whoami` — Current user
Prints the username of the currently logged-in user.
```
kali
```

### `hostname` — Machine name
Prints the system's network hostname.
```
kali
```

---

## Part C — Directory Management

Created the lab structure with a single command:
```bash
mkdir -p CyberSecurity_Lab/{Networking,Linux,CyberSecurity,EthicalHacking,Reports}
```

`tree` output after creation:
```
.
├── CyberSecurity
├── EthicalHacking
├── Linux
├── Networking
└── Reports
6 directories, 0 files
```

---

## Part D — File Management

### Commands performed
| Action | Command | What it does |
|--------|---------|--------------|
| Create | `touch notes.txt commands.txt report.txt` | Creates empty files |
| Copy   | `cp notes.txt ../Reports/notes_copy.txt` | Copies a file to another folder |
| Move   | `mv commands.txt ../CyberSecurity/` | Moves a file to another folder |
| Rename | `mv report.txt report_final.txt` | Renames a file (move within same dir) |
| Delete | `rm report_final.txt` | Removes a file |

### Output

Files after `touch`:
```
total 0
-rw-r--r-- 1 kali kali 0 Jun 13 22:05 commands.txt
-rw-r--r-- 1 kali kali 0 Jun 13 22:05 notes.txt
-rw-r--r-- 1 kali kali 0 Jun 13 22:05 report.txt
```

After copy + move + rename:
```
total 0
-rw-r--r-- 1 kali kali 0 Jun 13 22:05 notes.txt
-rw-r--r-- 1 kali kali 0 Jun 13 22:05 report_final.txt
```

After delete:
```
total 0
-rw-r--r-- 1 kali kali 0 Jun 13 22:05 notes.txt
```

Final structure (`tree`):
```
.
├── CyberSecurity
│   └── commands.txt
├── EthicalHacking
├── Linux
│   └── notes.txt
├── Networking
└── Reports
    └── notes_copy.txt
6 directories, 3 files
```

---

## Part E — System Information Collection

```bash
uname -a; hostname; whoami; date; uptime; pwd
```

Output:
```
Linux kali 6.3.0-kali1-arm64 #1 SMP Debian 6.3.7-1kali1 (2023-06-29) aarch64 GNU/Linux
kali
kali
Sat Jun 13 22:05:55 PDT 2026
 22:05:55 up 4 min,  1 user,  load average: 0.02, 0.03, 0.00
/home/kali/CyberSecurity_Lab
```

### Recorded values
| Item | Value |
|------|-------|
| Kernel Version | 6.3.0-kali1-arm64 (Debian 6.3.7-1kali1) |
| Architecture | aarch64 (ARM64) |
| Username | kali |
| Current Directory | /home/kali/CyberSecurity_Lab |
| Current Date & Time | Sat Jun 13 22:05:55 PDT 2026 |
| System Uptime | 4 minutes, 1 user, load avg 0.02 / 0.03 / 0.00 |
