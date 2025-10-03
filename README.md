# Home Lab: Active Directory + Windows + RHEL Integration

## 1. Lab Setup

* **Windows Server VM** (Evaluation) installed on ESXi
* **RHEL 9.5 VM** installed on ESXi
* **Windows 11 laptop** as a client
* ESXi host has static IP and VMs are networked to same subnet

---

## 2. Windows AD Domain Setup

### 2.1 Configure Windows Server

1. Set **static IP** on Windows Server.
2. Set **DNS** to itself (`192.168.1.xxx`) for AD resolution.

### 2.2 Install Active Directory Domain Services (AD DS)

1. Open Server Manager → Add Roles and Features.
2. Select **Active Directory Domain Services**.
3. Complete installation.

### 2.3 Promote Server to Domain Controller

1. In Server Manager → Notifications → Promote this server to a domain controller.
2. Select **Add a new forest** → Root domain: `home.lab`
3. Complete wizard (DNS options, paths, prerequisites check).
4. Reboot when prompted.

### 2.4 Create Organizational Unit and Users

1. Open **Active Directory Users and Computers (ADUC)**.
2. Create a new OU: `LabUsers`
3. Add new users under `LabUsers`: `bbulitzer`, `user2`

### 2.5 Join Windows 11 Laptop to Domain

1. Settings → System → About → Join domain → `home.lab`
2. Enter **AD credentials** for domain join.
3. Restart laptop.
4. Verify login using new AD users.

---

## 3. RHEL Integration via SSSD

### 3.1 Configure RHEL Networking

1. Set **static IP** via NetworkManager.
2. Set **DNS** to point to AD DC.

   ```bash
   sudo nmcli connection modify <connection_name> ipv4.dns "192.168.1.xxx"
   sudo nmcli connection modify <connection_name> ipv4.ignore-auto-dns yes
   sudo systemctl restart NetworkManager
   ```
3. Set **hostname** to match domain: `rhel1.home.lab`

### 3.2 Install Required Packages

```bash
sudo dnf install -y sssd realmd oddjob oddjob-mkhomedir adcli samba-common-tools
```

### 3.3 Join Domain

```bash
sudo realm join --user=Administrator home.lab
```

* This auto-generates `/etc/sssd/sssd.conf`
* Creates `/var/lib/sss/pipes/private`

### 3.4 Start and Enable SSSD

```bash
sudo systemctl start sssd
sudo systemctl enable sssd
sudo systemctl status sssd
```

### 3.5 Test AD Users on RHEL

```bash
id bbulitzer@home.lab
getent passwd bbulitzer@home.lab
```

* Use **fully qualified usernames** unless `use_fully_qualified_names = False` in `sssd.conf`

---

## 4. Notes / Lessons Learned

* Always let **realmd** handle initial SSSD configuration to avoid missing `/private` directories or config errors.
* DNS must resolve the domain **before joining**.
* Hostname must match **AD domain structure**.
* Fully qualified names (`user@domain`) are required by default for SSSD login.
* After joining, AD users can log in to both Windows and Linux clients within the domain.
* Keep snapshots of VMs to easily revert in case of misconfiguration.

---

## 5. Next Steps (Optional Lab Enhancements)

* Test **home directory auto-creation** with `oddjob-mkhomedir`
* Explore **AD groups and permissions** for Linux clients
* Experiment with **GPO-like policies** on Linux via SSSD and sudo rules
* Add additional Linux VMs to see scaling and domain integration

