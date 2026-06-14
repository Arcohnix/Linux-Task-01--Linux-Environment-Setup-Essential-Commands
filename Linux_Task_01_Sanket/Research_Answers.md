# Linux Task 01 — Part F: Research Activity

## 1. What is Linux?

Linux is a free and open-source operating system kernel first released by Linus Torvalds in 1991. In everyday usage, "Linux" refers to the full operating systems (distributions) built around that kernel — combining the kernel with system utilities, a shell, package managers, and desktop or server software. It is Unix-like, multi-user, and multitasking, and it powers everything from smartphones (Android) and embedded devices to the majority of web servers, cloud infrastructure, and supercomputers.

## 2. Why is Linux important in Cyber Security?

- **Most servers run on Linux**, so attackers and defenders both need to understand it to secure or assess real targets.
- **Security tooling is Linux-first.** Distributions like Kali and Parrot ship with hundreds of pre-installed penetration-testing, forensics, and network-analysis tools (Nmap, Wireshark, Metasploit, etc.).
- **Transparency and control.** Being open source, its code can be audited, and administrators get fine-grained control over processes, permissions, networking, and logging.
- **Scripting and automation.** The shell makes it easy to automate scanning, monitoring, and incident-response tasks.
- **Strong permission model.** The user/group/permission system is fundamental to access control and least-privilege security.

## 3. Difference between Linux and Windows

| Aspect | Linux | Windows |
|--------|-------|---------|
| License | Free, open source | Proprietary, paid license |
| Source code | Publicly available | Closed |
| Cost | Free for most distros | Paid |
| Interface | CLI-first, optional GUI | GUI-first |
| Customization | Highly customizable | Limited |
| File system | ext4, xfs, btrfs, etc. | NTFS, FAT32 |
| Security model | Strong permissions, runs as non-root by default | UAC-based, historically larger malware target |
| Common use | Servers, cloud, security, dev | Desktops, gaming, office |
| Package management | apt, dnf, pacman | .exe/.msi installers, Store |

## 4. What is a Linux Distribution?

A Linux distribution (distro) is a complete, ready-to-use operating system that bundles the Linux kernel with a collection of software: a package manager, system libraries, utilities, a shell, and usually a desktop environment. Different distros target different needs — for example Ubuntu (general desktop/server), Debian (stability), Kali/Parrot (security testing), CentOS/RHEL (enterprise servers), and Arch (minimal, customizable). They differ in package managers, default tools, release cycles, and philosophy, but all share the same underlying kernel.

## 5. Why do Ethical Hackers prefer Linux-based operating systems?

- **Pre-loaded security tools** — security distros come with the full toolkit ready to go.
- **Powerful terminal & scripting** for automating recon, exploitation, and reporting.
- **Open source & transparent**, so behaviour can be inspected and trusted.
- **Fine-grained control** over the network stack, raw sockets, and packet crafting that many tools require.
- **Stability and low resource use**, ideal for running in VMs and on limited hardware.
- **Free and flexible**, easy to spin up, snapshot, and reset in virtual labs.
- **Closely mirrors real targets**, since most servers are Linux — testing on the same platform is realistic.
