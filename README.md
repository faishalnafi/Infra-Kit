# Infra-Kit
Reusable Infrastructure as Code (IaC) templates, automation playbooks, container stacks, and server configuration blueprints.

---

## Struktur Ansible (Standar Korporasi)

Secara standar korporasi (*Separation of Concerns*), playbook **dipisah berdasarkan siklus hidupnya** namun tetap dapat dijalankan sekaligus melalui **master playbook (`site.yml`)**:

```text
Ansible/
├── ansible.cfg                       # Konfigurasi global + output YAML & timer di terminal
├── inventory.ini.example             # Contoh daftar host & kredensial SSH
├── site.yml                          # Master playbook (menjalankan Stage 1 s.d. Stage 11 berurutan)
└── playbooks/
    ├── 01-update-linux.yml           # Stage 1: Update paket seluruh family induk Linux
    ├── 02-system-hardening.yml       # Stage 2: Timezone WIB, user nafi + sudo, & CIS SSH hardening (port 20022)
    ├── 03-fail2ban.yml               # Stage 3: Instalasi & konfigurasi Fail2ban untuk port krusial
    ├── 04-unattended-upgrades.yml    # Stage 4: Auto-update keamanan (Unattended Upgrades)
    ├── 05-install-monitoring-tools.yml # Stage 5: Instalasi tools monitoring (htop, btop, duf, dll.)
    ├── 06-firewall.yml               # Stage 6: Host firewall default-deny (ufw / firewalld / nftables)
    ├── 07-ntp-chrony.yml             # Stage 7: Sinkronisasi waktu NTP menggunakan Chrony
    ├── 08-kernel-sysctl.yml          # Stage 8: Kernel & network hardening (sysctl & TCP BBR)
    ├── 09-swap-memory.yml            # Stage 9: Swapfile darurat 2 GB & VM memory tuning
    ├── 10-log-limits.yml             # Stage 10: Batas ukuran log systemd-journald & logrotate
    └── 11-hostname-ulimit.yml        # Stage 11: Hostname opsional & batas open files (nofile 65535)
```

---

## 6 Family Induk Linux yang Didukung

`01-update-linux.yml` mendeteksi `ansible_os_family` secara otomatis dan mendukung seluruh family induk utama di Linux:

| No | OS Family (`ansible_os_family`) | Contoh Distribusi | Package Manager |
| :--- | :--- | :--- | :--- |
| 1 | **Debian** | Debian, Ubuntu, Linux Mint, Kali, Pop!_OS | `apt` |
| 2 | **RedHat** | RHEL, Rocky Linux, AlmaLinux, CentOS, Fedora, Oracle Linux | `dnf` / `yum` |
| 3 | **Suse** | SLES, openSUSE Leap, openSUSE Tumbleweed | `zypper` |
| 4 | **Archlinux** | Arch Linux, Manjaro, EndeavourOS | `pacman` |
| 5 | **Alpine** | Alpine Linux | `apk` |
| 6 | **Gentoo** | Gentoo, Funtoo | `emerge` (Portage) |

---

## Fitur Utama Playbook

### 1. `playbooks/01-update-linux.yml`
- Validasi OS family sebelum eksekusi.
- Update & upgrade paket sesuai masing-masing family induk.
- Deteksi kebutuhan reboot secara otomatis (`/var/run/reboot-required`, `needs-restarting -r`, `zypper needs-rebooting`, dll.).
- Opsi `auto_reboot: false` secara default (aktifkan dengan `-e "auto_reboot=true"`).

### 2. `playbooks/02-system-hardening.yml`
- **Timezone:** Mengatur zona waktu sistem ke **WIB (`Asia/Jakarta`)**.
- **User & Sudo:** Membuat user `nafi`, mengatur password, dan memasukkannya ke grup `sudo` (Debian) atau `wheel` (RedHat/SUSE/Arch/Alpine/Gentoo).
- **Whitelist Login & Lock User Lain:** Mengunci akses login `root` dan semua user interaktif lain **kecuali** yang ada di daftar:
  `[nafi, siadmin, hiadmin, diadmin, niadmin, meadmin]`
  *(User selain `nafi` pada daftar tersebut hanya menjadi pengecualian: tidak dibuat jika tidak ada, dan tidak dihapus/dikunci jika sudah ada).*
- **SSH Key-First / Fallback Password, CIS Hardening & Migrasi Port `20022`:**
  - `PubkeyAuthentication yes` -> Jika login terdeteksi menggunakan SSH key yang valid, **langsung masuk tanpa diminta password**.
  - `PasswordAuthentication yes` -> Jika tidak menggunakan SSH key, **wajib memasukkan password**.
  - **Parameter Tambahan CIS:** `MaxAuthTries 3`, `LoginGraceTime 30`, `ClientAliveInterval 300`, `ClientAliveCountMax 2`, `X11Forwarding no`, `AllowAgentForwarding no`, `MaxSessions 10`, dan `AllowTcpForwarding yes` (agar SSH Tunnel / VS Code Remote tetap bisa dipakai).
  - **Migrasi Port 2 Tahap Aman (`22` -> `20022`)**:
    1. Membuka port `20022` (termasuk SELinux `semanage` & `firewalld`/`ufw` jika aktif), restart SSH, lalu mengetes port `20022` dapat diakses (`[SSH PORT TEST 1]`).
    2. Mengalihkan koneksi Ansible ke `20022`, menghapus semua konfigurasi `Port 22` di `sshd_config` & `sshd_config.d/*.conf`, restart SSH, lalu mengetes port `22` **tidak dapat diakses** (`[SSH PORT TEST 2]`).
  - Validasi otomatis dengan `sshd -t` sebelum setiap restart SSH agar mencegah *lockout*. *(Untuk eksekusi ulang berikutnya, set `ansible_port=20022` di `inventory.ini`).*

### 3. `playbooks/03-fail2ban.yml`
- Menginstal **Fail2ban** di seluruh family Linux (termasuk `epel-release` otomatis untuk RHEL/Rocky/AlmaLinux).
- Mengaktifkan jail untuk **SSH port `20022`** (`[sshd]`), **penyerang berulang (`[recidive]`)**, serta otomatis mengaktifkan jail **Nginx/Apache (`80, 443`)** jika log web server terdeteksi di host.
- Self-test otomatis via `fail2ban-client status` & `fail2ban-client status sshd` (`[FAIL2BAN REPORT]`).

### 4. `playbooks/04-unattended-upgrades.yml`
- Mengaktifkan **auto-update keamanan otomatis** sesuai family OS:
  - **Debian/Ubuntu:** `unattended-upgrades` (`/etc/apt/apt.conf.d/20auto-upgrades` & `51infra-kit-unattended-upgrades`).
  - **RedHat (`dnf`/`yum`):** `dnf-automatic` (`upgrade_type = security`, `dnf-automatic.timer`) atau `yum-cron`.
  - **SUSE:** `systemd` timer harian untuk `zypper patch --category security`.
  - **Alpine:** `crond` harian di `/etc/periodic/daily/infra-kit-security-update`.
- Self-test otomatis dan ringkasan `[UNATTENDED-UPGRADES]` di terminal.

### 5. `playbooks/05-install-monitoring-tools.yml`
- Menginstal paket monitoring & diagnostik (`htop`, `ncdu`, `btop`, `iotop`, `nethogs`, `duf`, `sysstat`) di seluruh **6 family induk Linux** (otomatis memasang `epel-release` pada RedHat/Rocky/AlmaLinux serta mengaktifkan `sysstat`/`sar` collector).
- Self-test binary tiap tool dan ringkasan `[TOOLS REPORT]` di terminal.

### 6. `playbooks/06-firewall.yml`
- Mengaktifkan **host firewall *default-deny*** (*deny incoming*, *allow outgoing*) lintas 6 family Linux:
  - **Debian & Archlinux:** `ufw` (menghapus aturan legacy port `22`/OpenSSH otomatis).
  - **RedHat & SUSE:** `firewalld` (menghapus service `ssh` dan port `22/tcp` otomatis).
  - **Alpine & Gentoo:** `nftables` dengan tabel khusus `inet infra_kit_filter` (tanpa `flush ruleset` agar chain Docker tetap aman).
- Port masuk yang dibuka secara default: **`20022/tcp`**, **`80/tcp`**, **`443/tcp`**, dan **`443/udp`**.
- Self-test status firewall aktif dan ringkasan `[FIREWALL REPORT]` di terminal.

### 7. `playbooks/07-ntp-chrony.yml`
- Menginstal dan mengaktifkan **Chrony** di seluruh **6 family induk Linux**.
- Menggunakan **NTP Pool Indonesia** (`0..3.id.pool.ntp.org iburst`) dengan fallback `time.cloudflare.com` dan `time.google.com`.
- Self-test via `chronyc tracking` & `chronyc sources` serta ringkasan `[NTP REPORT]` di terminal.

### 8. `playbooks/08-kernel-sysctl.yml`
- Menerapkan hardening kernel & jaringan di `/etc/sysctl.d/99-infra-kit-hardening.conf`:
  - **Siap Docker/VPN:** `net.ipv4.ip_forward = 1` dan IPv6 tetap aktif (`disable_ipv6 = 0`).
  - **TCP BBR:** Mengaktifkan `net.core.default_qdisc = fq` & `net.ipv4.tcp_congestion_control = bbr` (dengan *graceful fallback* jika kernel tidak mendukung `tcp_bbr`).
  - **Proteksi Kernel & Jaringan:** `tcp_syncookies = 1`, `rp_filter = 1`, menonaktifkan ICMP redirect & source routing, `randomize_va_space = 2`, `kptr_restrict = 2`, `dmesg_restrict = 1`, `protected_hardlinks/symlinks = 1`, `suid_dumpable = 0`, dan `fs.file-max = 2097152`.
- Self-test parameter aktif via `sysctl` + `assert` dan ringkasan `[SYSCTL REPORT]` di terminal.

### 9. `playbooks/09-swap-memory.yml`
- Membuat `/swapfile` darurat sebesar **2 GB (2048 MB)** **hanya jika** VPS belum memiliki swap aktif (aman untuk `ext4`, `xfs` via `dd`, dan `btrfs` via `mkswapfile`/NoCOW; otomatis dilewati pada container atau filesystem `zfs`).
- Menambahkan entry permanen di `/etc/fstab` serta mengatur tuning memori di `/etc/sysctl.d/98-infra-kit-memory.conf` (`vm.swappiness = 10` dan `vm.vfs_cache_pressure = 50`).
- Self-test via `swapon --show`, `free -h`, `sysctl` + `assert` dan ringkasan `[SWAP & MEMORY REPORT]` di terminal.

### 10. `playbooks/10-log-limits.yml`
- Membatasi ukuran & retensi log `systemd-journald` di `/etc/systemd/journald.conf.d/99-infra-kit-limits.conf` (**`SystemMaxUse=500M`**, **`MaxRetentionSec=1month`**, **`Compress=yes`**), lalu langsung menjalankan `journalctl --vacuum-size=500M --vacuum-time=30d`.
- Menginstal `logrotate` lintas **6 family induk Linux**, mengaktifkan `compress` di `/etc/logrotate.conf`, serta menyalakan `logrotate.timer` (systemd) atau `crond` (Alpine).
- Self-test status `systemd-journald`, `journalctl --disk-usage`, dan `logrotate --version` dengan ringkasan `[LOG LIMITS REPORT]` di terminal.

### 11. `playbooks/11-hostname-ulimit.yml`
- **Hostname (Opsional):** Secara default **tidak mengubah hostname bawaan VPS** (`manage_hostname: false`). Jika ingin menyamakan hostname OS dengan `inventory_hostname` dan memperbarui `/etc/hosts`, jalankan dengan `-e "manage_hostname=true"`.
- **Open Files (`ulimit` / `nofile`):** Mengatur batas **`65535`** (soft & hard) di PAM (`/etc/security/limits.d/99-infra-kit-nofile.conf`), `systemd` (`DefaultLimitNOFILE=65535:65535` + `daemon-reexec`), dan Alpine OpenRC (`/etc/rc.conf` `rc_ulimit`).
- Self-test hostname, drop-in PAM, dan `DefaultLimitNOFILE` systemd dengan ringkasan `[HOSTNAME & ULIMIT REPORT]` di terminal.

---

## Cara Menjalankan & Memantau Feedback Terminal

Masuk ke folder `Ansible/`, salin `inventory.ini.example` menjadi `inventory.ini`, lalu jalankan:

```bash
cd Ansible
cp inventory.ini.example inventory.ini
```

### Menjalankan Semua Tahap Sekaligus (`site.yml`)
```bash
ansible-playbook site.yml
```

### Menjalankan Secara Terpisah
```bash
# Hanya update OS (dengan dry-run terlebih dahulu jika perlu)
ansible-playbook playbooks/01-update-linux.yml --check
ansible-playbook playbooks/01-update-linux.yml

# Hanya konfigurasi timezone, user, dan SSH hardening
ansible-playbook playbooks/02-system-hardening.yml

# Sinkronkan hostname OS ke nama host di inventory (opsional, default nonaktif)
ansible-playbook playbooks/11-hostname-ulimit.yml -e "manage_hostname=true"
```

### Output & Self-Test Otomatis di Terminal
`ansible.cfg` sudah mengaktifkan `stdout_callback = yaml` serta `profile_tasks` dan `timer`. Setiap playbook juga menjalankan **Self-Test (`assert` + `debug`)** di akhir eksekusi sehingga Anda langsung melihat hasil verifikasi di terminal tanpa perlu SSH manual untuk mengecek:
- **`[UPDATE RESULT]`**: Hostname, OS & versi, kernel aktif, status update, dan status perlu reboot atau tidak.
- **`[HARDENING REPORT]`**:
  - `Test 1`: Verifikasi `date +"%Z %z"` bernilai `WIB +0700`.
  - `Test 2`: Verifikasi `id nafi` terdaftar di grup `sudo`/`wheel`.
  - `Test 3`: Verifikasi konfigurasi aktif `sshd -T` (`port 20022`, tidak ada `port 22`, `permitrootlogin no`, `pubkeyauthentication yes`, `passwordauthentication yes`, `maxauthtries 3`, `x11forwarding no`, `allowtcpforwarding yes`, dan `allowusers`), ditambah hasil `[SSH PORT TEST 1]` (port `20022` dapat diakses) dan `[SSH PORT TEST 2]` (port `22` tidak dapat diakses).
- **`[FIREWALL REPORT]`**: Backend firewall (`ufw`/`firewalld`/`nftables`), kebijakan *default-deny*, daftar port TCP/UDP yang dibuka, serta output aturan aktif.
- **`[NTP REPORT]`**: Path konfigurasi Chrony, waktu sistem terbaru, output `chronyc tracking`, dan `chronyc sources`.
- **`[SYSCTL REPORT]`**: Versi kernel, status TCP BBR (`AKTIF` / `FALLBACK`), serta nilai parameter `sysctl` yang terverifikasi.
- **`[SWAP & MEMORY REPORT]`**: Tipe root filesystem, aksi swapfile (`DIBUAT BARU` / `DIPERTAHANKAN` / `DILEWATI`), nilai `vm.swappiness`/`vm.vfs_cache_pressure`, `swapon --show`, dan `free -h`.
- **`[LOG LIMITS REPORT]`**: Konfigurasi `SystemMaxUse`/`MaxRetentionSec`/`Compress`, penggunaan disk `journalctl --disk-usage`, dan versi `logrotate`.
- **`[HOSTNAME & ULIMIT REPORT]`**: Hostname OS aktif, kebijakan hostname (`DIPERTAHANKAN` / `DIUBAH`), batas PAM `nofile`, dan `DefaultLimitNOFILE` systemd/OpenRC.

---

## Standar Kontribusi & Commit

Setiap perubahan pada repositori **Infra-Kit** wajib dicatat secara atomik menggunakan format [Conventional Commits v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):

```text
<type>(<scope>): <description>
```

Contoh tipe commit yang umum digunakan:
- `feat(ansible): ...` — Penambahan playbook, fitur, atau automasi baru.
- `fix(ansible): ...` — Perbaikan bug atau kesalahan konfigurasi.
- `docs(readme): ...` — Pembaruan dokumentasi.
- `chore(git): ...` / `chore(ansible): ...` — Pemeliharaan konfigurasi, `.gitignore`, atau template.
