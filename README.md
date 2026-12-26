# Infra-Kit
Reusable Infrastructure as Code (IaC) templates, automation playbooks, container stacks, and server configuration blueprints.

---

## Struktur Ansible (Standar Korporasi)

Secara standar korporasi (*Separation of Concerns*), playbook **dipisah berdasarkan siklus hidupnya** namun tetap dapat dijalankan sekaligus melalui **master playbook (`site.yml`)**:

```text
Ansible/
├── ansible.cfg                       # Konfigurasi global + output YAML & timer di terminal
├── inventory.ini.example             # Contoh daftar host & kredensial SSH
├── site.yml                          # Master playbook (menjalankan Stage 1 & Stage 2 berurutan)
└── playbooks/
    ├── 01-update-linux.yml           # Stage 1: Update paket seluruh family induk Linux
    ├── 02-system-hardening.yml       # Stage 2: Timezone WIB, user nafi + sudo, & SSH hardening (port 20022)
    ├── 03-fail2ban.yml               # Stage 3: Instalasi & konfigurasi Fail2ban untuk port krusial
    ├── 04-unattended-upgrades.yml    # Stage 4: Auto-update keamanan (Unattended Upgrades)
    └── 05-install-monitoring-tools.yml # Stage 5: Instalasi tools monitoring (htop, btop, duf, dll.)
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
- **SSH Key-First / Fallback Password & Migrasi Port `20022`:**
  - `PubkeyAuthentication yes` -> Jika login terdeteksi menggunakan SSH key yang valid, **langsung masuk tanpa diminta password**.
  - `PasswordAuthentication yes` -> Jika tidak menggunakan SSH key, **wajib memasukkan password**.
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
```

### Output & Self-Test Otomatis di Terminal
`ansible.cfg` sudah mengaktifkan `stdout_callback = yaml` serta `profile_tasks` dan `timer`. Setiap playbook juga menjalankan **Self-Test (`assert` + `debug`)** di akhir eksekusi sehingga Anda langsung melihat hasil verifikasi di terminal tanpa perlu SSH manual untuk mengecek:
- **`[UPDATE RESULT]`**: Hostname, OS & versi, kernel aktif, status update, dan status perlu reboot atau tidak.
- **`[HARDENING REPORT]`**:
  - `Test 1`: Verifikasi `date +"%Z %z"` bernilai `WIB +0700`.
  - `Test 2`: Verifikasi `id nafi` terdaftar di grup `sudo`/`wheel`.
  - `Test 3`: Verifikasi konfigurasi aktif `sshd -T` (`port 20022`, tidak ada `port 22`, `permitrootlogin no`, `pubkeyauthentication yes`, `passwordauthentication yes`, dan `allowusers`), ditambah hasil `[SSH PORT TEST 1]` (port `20022` dapat diakses) dan `[SSH PORT TEST 2]` (port `22` tidak dapat diakses).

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
