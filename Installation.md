# Installation

Ghostline targets **Debian, Ubuntu and Kali Linux**. One file, `box.conf`, lists
every tool it needs; `install.sh` reads that list, and so does the RedZone box.
Both installs therefore match.

---

## Prerequisites

- A Debian-family Linux (Kali recommended, it ships most tools already).
- `git`, `bash` (4.x+), `pipx`, and `sudo` / root for the Debian packages.
- Internet access to install the Python tools.

---

## 1. Clone the repository

```bash
git clone https://github.com/WhiteMuush/Ghostline.git
cd Ghostline
chmod +x ghostline.sh
```

---

## 2. Run the installer

```bash
sudo ./install.sh
```

It reads `box.conf` and installs, in order:

1. **Debian packages** (`packages=`) with apt: `nmap`, `dnsrecon`, `ldap-utils`
   (`ldapsearch`), `samba-common-bin`, `smbclient` (`rpcclient`).
2. **Python tools** (`pipx=`), each pinned and installed in its own virtual
   environment with pipx, away from the system Python: Impacket, bloodhound-python,
   adidnsdump, NetExec (`nxc`), enum4linux-ng.

A pinned spec is either `name==version` (from PyPI) or `git+https://host/repo@tag`.
An unpinned spec is refused, and a failed install stops immediately naming the
tool. Nothing is cloned by hand and nothing touches the system Python.

Preview the actions without changing anything:

```bash
./install.sh --dry-run
```

---

## What gets installed

| Tool | Source (box.conf) | Command |
|------|-------------------|---------|
| nmap, dnsrecon, ldapsearch, rpcclient, smbclient | `packages=` (apt) | system path |
| Impacket | `pipx=` `impacket==…` | `impacket-GetNPUsers`, `impacket-secretsdump` |
| bloodhound-python | `pipx=` `bloodhound==…` | `bloodhound-python` |
| adidnsdump | `pipx=` `adidnsdump==…` | `adidnsdump` |
| NetExec | `pipx=` `git+…/NetExec@tag` | `nxc` (also RID brute force) |
| enum4linux-ng | `pipx=` `git+…/enum4linux-ng@tag` | `enum4linux-ng` |

To add or change a tool, edit `box.conf` (see
[Adding a tool](https://github.com/WhiteMuush/Ghostline/blob/main/docs/ADDING_A_TOOL.md)),
not `install.sh`.

---

## Manual installation (optional)

```bash
sudo apt update
sudo apt install -y nmap dnsrecon ldap-utils samba-common-bin smbclient pipx

pipx install 'impacket==0.13.1'
pipx install 'bloodhound==1.9.0'
pipx install 'adidnsdump==1.5.0'
pipx install 'git+https://github.com/Pennyw0rth/NetExec@v1.5.1'
pipx install 'git+https://github.com/cddmp/enum4linux-ng@v1.3.9'
```

Use the exact pins from `box.conf` so your install matches the project.

---

## Verifying the install

```bash
command -v nmap bloodhound-python impacket-secretsdump enum4linux-ng nxc
```

Missing tools are not fatal: each command checks for its binary and, if it is
absent, prints `is missing: add it to box.conf`. See
[Troubleshooting](Troubleshooting) if something does not resolve.
