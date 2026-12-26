# Infra-Kit
Reusable Infrastructure as Code (IaC) templates, automation playbooks, container stacks, and server configuration blueprints.

---

## Struktur Repositori

```text
Infra-Kit/
├── AI-Infra/                         # Blueprint infrastruktur AI/LLM & inference stack
├── Ansible/                          # Playbook automasi server Linux (Stage 1 s.d. Stage 22)
│   ├── ansible.cfg                   # Konfigurasi global Ansible, output YAML & timer
│   ├── inventory.ini.example         # Template daftar host & kredensial SSH
│   ├── site.yml                      # Master playbook (orkestrasi baseline Stage 1-16 + opt-in Stage 17-22)
│   └── playbooks/                    # Playbook modular per siklus hidup server
├── Architecture/                     # Diagram topologi, ADR (Architecture Decision Records), & desain sistem
├── Databases/                        # Konfigurasi, tuning, & blueprint backup database
│   └── postgresql/                   # Blueprint PostgreSQL 17
├── Docker/                           # Stack container & template Docker Compose
├── Observability/                    # Konfigurasi monitoring, alerting, & telemetry
│   ├── grafana/                      # Dashboard & provisioning Grafana
│   ├── otel/                         # Konfigurasi OpenTelemetry Collector
│   └── prometheus/                   # Alert rules & scrape config Prometheus
├── Scripts/                          # Utilitas shell script administrasi & recovery Linux
├── Terraform/                        # Direktori IaC Terraform/OpenTofu
│   ├── bootstrap/                    # Konfigurasi remote state backend & locking
│   ├── environments/                 # Konfigurasi per lingkungan (dev, staging, prod)
│   └── modules/                      # Modul Terraform/OpenTofu yang reusable
├── Tools/                            # Utilitas CLI & exporter infrastruktur (mis. berbasis Go)
├── .gitignore                        # Daftar file lokal/rahasia/state yang dikecualikan dari Git
├── LICENSE                           # Lisensi MIT
└── README.md                         # Dokumentasi utama repositori
```

---

## Prasyarat & Konfigurasi Dasar Ansible

### Prasyarat Control Node & Target Host
- **Control node:** Ansible dan Python 3 terpasang.
- **Target host:** Akses SSH aktif, Python tersedia, serta akun yang memiliki hak `sudo` (tanpa password atau menggunakan `--ask-become-pass`).

### Ringkasan `Ansible/ansible.cfg`
Konfigurasi global default yang diterapkan ketika perintah dijalankan dari dalam folder `Ansible/`:
- `inventory = inventory.ini` — Menggunakan file inventory lokal (`Ansible/inventory.ini`, dikecualikan di `.gitignore`).
- `host_key_checking = False` — Meniadakan prompt konfirmasi *host key* SSH saat provisioning awal.
- `retry_files_enabled = False` — Mencegah pembuatan file `*.retry`.
- `interpreter_python = auto_silent` — Memilih interpreter Python target secara otomatis tanpa peringatan berlebih.
- `stdout_callback = yaml` — Menampilkan output terminal dalam format YAML yang lebih mudah dibaca.
- `callbacks_enabled = profile_tasks, timer` — Menampilkan durasi eksekusi setiap task dan total waktu playbook.
- `[privilege_escalation]` — Mengaktifkan `become = True` dengan `become_method = sudo`.

### Ringkasan `Ansible/inventory.ini.example`
Template inventory menyediakan struktur grup berikut:
- `[debian]` dan `[redhat]` — Contoh pengelompokan host berdasarkan family OS.
- `[linux:children]` — Grup induk yang menggabungkan `debian` dan `redhat`.
- `[linux:vars]` — Variabel koneksi bersama (`ansible_user` dan `ansible_ssh_private_key_file`).
- `[monitoring]` *(opsional, dalam komentar)* — Menentukan host khusus untuk **Stage 13 (Prometheus)** dan **Stage 14 (Grafana)**. Jika grup `[monitoring]` tidak didefinisikan atau dikosongkan, `site.yml` akan memasang Prometheus dan Grafana pada seluruh host yang ditargetkan.
- `[swarm_managers]` dan `[swarm_workers]` *(opsional, dalam komentar)* — Menentukan peran node untuk **Stage 18 (Docker Swarm)**. Jika tidak didefinisikan, host pertama menjadi Primary Manager dan host lainnya menjadi Worker.

---

## Struktur Ansible

Secara standar (*Separation of Concerns*), playbook **dipisah berdasarkan siklus hidupnya** namun tetap dapat dijalankan sekaligus melalui **master playbook (`site.yml`)**:

```text
Ansible/
├── ansible.cfg                         # Konfigurasi global + output YAML & timer di terminal
├── inventory.ini.example               # Contoh daftar host & kredensial SSH
├── site.yml                            # Master playbook (Stage 1-16 otomatis, Stage 17-22 opt-in via --tags)
└── playbooks/
    ├── 01-update-linux.yml             # Stage 1: Update paket seluruh family induk Linux
    ├── 02-system-hardening.yml         # Stage 2: Timezone WIB, user nafi + sudo, & CIS SSH hardening (port 20022)
    ├── 03-fail2ban.yml                 # Stage 3: Instalasi & konfigurasi Fail2ban untuk port krusial
    ├── 04-unattended-upgrades.yml      # Stage 4: Auto-update keamanan (Unattended Upgrades)
    ├── 05-install-monitoring-tools.yml # Stage 5: Instalasi tools monitoring (htop, btop, duf, dll.)
    ├── 06-firewall.yml                 # Stage 6: Host firewall default-deny (ufw / firewalld / nftables)
    ├── 07-ntp-chrony.yml               # Stage 7: Sinkronisasi waktu NTP menggunakan Chrony
    ├── 08-kernel-sysctl.yml            # Stage 8: Kernel & network hardening (sysctl & TCP BBR)
    ├── 09-swap-memory.yml              # Stage 9: Swapfile darurat 2 GB & VM memory tuning
    ├── 10-log-limits.yml               # Stage 10: Batas ukuran log systemd-journald & logrotate
    ├── 11-hostname-ulimit.yml          # Stage 11: Hostname opsional & batas open files (nofile 65535)
    ├── 12-qemu-guest-agent.yml         # Stage 12: Instalasi & aktivasi QEMU Guest Agent (VM KVM/QEMU)
    ├── 13-prometheus.yml               # Stage 13: Instalasi & konfigurasi Prometheus 3.x + Node Exporter
    ├── 14-grafana.yml                  # Stage 14: Instalasi & konfigurasi Grafana OSS + datasource Prometheus
    ├── 15-auditd.yml                   # Stage 15: Audit log sistem (auditd) & CIS baseline rules
    ├── 16-mac-security.yml             # Stage 16: Mandatory Access Control (SELinux / AppArmor)
    ├── 17-docker.yml                   # Stage 17 (Opt-in): Docker Engine & Compose Plugin (6 family Linux)
    ├── 18-docker-swarm.yml             # Stage 18 (Opt-in): Inisialisasi & join cluster Docker Swarm
    ├── 19-portainer.yml                # Stage 19 (Opt-in): Portainer CE (Standalone / Swarm)
    ├── 20-dokploy.yml                  # Stage 20 (Opt-in): Dokploy PaaS (Docker Swarm)
    ├── 21-aapanel.yml                  # Stage 21 (Opt-in): aaPanel Hosting Control Panel
    └── 22-cyberpanel.yml               # Stage 22 (Opt-in): CyberPanel (OpenLiteSpeed)
```

---

## 6 Family Induk Linux yang Didukung

Playbook lintas repositori ini mendeteksi `ansible_os_family` secara otomatis dan mendukung seluruh 6 family induk utama Linux:

| No | OS Family (`ansible_os_family`) | Contoh Distribusi | Package Manager |
| :--- | :--- | :--- | :--- |
| 1 | **Debian** | Debian, Ubuntu, Linux Mint, Kali, Pop!_OS | `apt` |
| 2 | **RedHat** | RHEL, Rocky Linux, AlmaLinux, CentOS, Fedora, Oracle Linux | `dnf` / `yum` |
| 3 | **Suse** | SLES, openSUSE Leap, openSUSE Tumbleweed | `zypper` |
| 4 | **Archlinux** | Arch Linux, Manjaro, EndeavourOS | `pacman` |
| 5 | **Alpine** | Alpine Linux | `apk` |
| 6 | **Gentoo** | Gentoo, Funtoo | `emerge` (Portage) |

---

## Fitur Utama & Variabel Penting Playbook

### 1. `playbooks/01-update-linux.yml`
- Validasi OS family sebelum eksekusi.
- Update & upgrade paket sesuai masing-masing family induk.
- Deteksi kebutuhan reboot secara otomatis (`/var/run/reboot-required`, `needs-restarting -r`, `zypper needs-rebooting`, dll.).
- **Variabel penting:**
  - `apt_upgrade_type: "safe"` (pilihan untuk Debian/Ubuntu: `safe` | `full` | `dist` | `yes`).
  - `auto_reboot: false` (aktifkan dengan `-e "auto_reboot=true"`).
  - `reboot_timeout: 300`.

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
- **Variabel penting:**
  - `primary_user_password` — **Wajib diisi** saat eksekusi melalui `-e "primary_user_password=..."` atau Ansible Vault (playbook menjalankan validasi `assert` agar password tidak pernah di-hardcode di repositori).
  - `primary_user_ssh_pubkey: ""` (opsional, untuk langsung menanam SSH public key bagi `primary_user`).
  - `target_timezone: "Asia/Jakarta"`, `primary_user: "nafi"`, `allowed_login_users`.
  - `ssh_target_port: 20022`, `ssh_max_auth_tries: 3`, `ssh_login_grace_time: 30`, `ssh_client_alive_interval: 300`, `ssh_client_alive_count_max: 2`, `ssh_allow_tcp_forwarding: "yes"`, `ssh_password_authentication: "yes"`.

### 3. `playbooks/03-fail2ban.yml`
- Menginstal **Fail2ban** di seluruh family Linux (termasuk `epel-release` otomatis untuk RHEL/Rocky/AlmaLinux serta `python3-systemd` pada Debian untuk dukungan backend `journald`).
- Mengaktifkan jail untuk **SSH port `20022`** (`[sshd]`), **penyerang berulang (`[recidive]`)**, serta otomatis mengaktifkan jail **Nginx/Apache (`80, 443`)** jika log web server terdeteksi di host.
- Self-test otomatis via `fail2ban-client status` & `fail2ban-client status sshd` (`[FAIL2BAN REPORT]`).
- **Variabel penting:** `fail2ban_ssh_port: 20022`, `fail2ban_bantime: "1h"`, `fail2ban_findtime: "10m"`, `fail2ban_maxretry: 5`, `fail2ban_ignoreip: "127.0.0.1/8 ::1"`.

### 4. `playbooks/04-unattended-upgrades.yml`
- Mengaktifkan **auto-update keamanan otomatis** sesuai family OS:
  - **Debian/Ubuntu:** `unattended-upgrades` (`/etc/apt/apt.conf.d/20auto-upgrades` & `51infra-kit-unattended-upgrades`).
  - **RedHat (`dnf`/`yum`):** `dnf-automatic` (`upgrade_type = security`, `dnf-automatic.timer`) atau `yum-cron`.
  - **SUSE:** `systemd` timer harian untuk `zypper patch --category security`.
  - **Alpine:** `crond` harian di `/etc/periodic/daily/infra-kit-security-update`.
- Self-test otomatis dan ringkasan `[UNATTENDED-UPGRADES]` di terminal.
- **Variabel penting:** `auto_reboot_on_security_update: false`, `auto_reboot_time: "03:00"`.

### 5. `playbooks/05-install-monitoring-tools.yml`
- Menginstal paket monitoring & diagnostik di seluruh **6 family induk Linux** (otomatis memasang `epel-release` pada RedHat/Rocky/AlmaLinux serta mengaktifkan `sysstat`/`sar` collector).
- Self-test binary tiap tool dan ringkasan `[TOOLS REPORT]` di terminal.
- **Variabel penting:** `monitoring_tools` (default: `htop`, `ncdu`, `btop`, `iotop`, `nethogs`, `duf`, `sysstat`).

### 6. `playbooks/06-firewall.yml`
- Mengaktifkan **host firewall *default-deny*** (*deny incoming*, *allow outgoing*) lintas 6 family Linux:
  - **Debian & Archlinux:** `ufw` (menghapus aturan legacy port `22`/OpenSSH otomatis).
  - **RedHat & SUSE:** `firewalld` (menghapus service `ssh` dan port `22/tcp` otomatis).
  - **Alpine & Gentoo:** `nftables` dengan tabel khusus `inet infra_kit_filter` (tanpa `flush ruleset` agar chain Docker tetap aman).
- Self-test status firewall aktif dan ringkasan `[FIREWALL REPORT]` di terminal.
- **Variabel penting:** `firewall_ssh_port: 20022`, `firewall_allowed_tcp_ports: [20022, 80, 443]`, `firewall_allowed_udp_ports: [443]`.

### 7. `playbooks/07-ntp-chrony.yml`
- Menginstal dan mengaktifkan **Chrony** di seluruh **6 family induk Linux**.
- Menggunakan **NTP Pool Indonesia** (`0..3.id.pool.ntp.org iburst`) dengan fallback `time.cloudflare.com` dan `time.google.com`.
- Self-test via `chronyc tracking` & `chronyc sources` serta ringkasan `[NTP REPORT]` di terminal.
- **Variabel penting:** `ntp_pools`, `ntp_fallback_servers`.

### 8. `playbooks/08-kernel-sysctl.yml`
- Menerapkan hardening kernel & jaringan di `/etc/sysctl.d/99-infra-kit-hardening.conf`:
  - **Siap Docker/VPN:** `net.ipv4.ip_forward = 1` dan IPv6 tetap aktif (`disable_ipv6 = 0`).
  - **TCP BBR:** Mengaktifkan `net.core.default_qdisc = fq` & `net.ipv4.tcp_congestion_control = bbr` (dengan persistensi modul di `/etc/modules-load.d/infra-kit-bbr.conf` dan *graceful fallback* jika kernel tidak mendukung `tcp_bbr`).
  - **Proteksi Kernel & Jaringan:** `tcp_syncookies = 1`, `rp_filter = 1`, menonaktifkan ICMP redirect & source routing, `randomize_va_space = 2`, `kptr_restrict = 2`, `dmesg_restrict = 1`, `protected_hardlinks/symlinks = 1`, `suid_dumpable = 0`, dan `fs.file-max = 2097152`.
- Self-test parameter aktif via `sysctl` + `assert` dan ringkasan `[SYSCTL REPORT]` di terminal.
- **Variabel penting:** `sysctl_enable_ip_forward: 1`, `sysctl_disable_ipv6: 0`, `sysctl_enable_bbr: true`.

### 9. `playbooks/09-swap-memory.yml`
- Membuat `/swapfile` darurat sebesar **2 GB (2048 MB)** **hanya jika** VPS belum memiliki swap aktif (aman untuk `ext4`, `xfs` via `dd`, dan `btrfs` via `mkswapfile`/NoCOW; otomatis dilewati pada container atau filesystem `zfs`).
- Menambahkan entry permanen di `/etc/fstab` serta mengatur tuning memori di `/etc/sysctl.d/98-infra-kit-memory.conf` (`vm.swappiness = 10` dan `vm.vfs_cache_pressure = 50`).
- Self-test via `swapon --show`, `free -h`, `sysctl` + `assert` dan ringkasan `[SWAP & MEMORY REPORT]` di terminal.
- **Variabel penting:** `swap_file_path: "/swapfile"`, `swap_file_size_mb: 2048`, `vm_swappiness: 10`, `vm_vfs_cache_pressure: 50`.

### 10. `playbooks/10-log-limits.yml`
- Membatasi ukuran & retensi log `systemd-journald` di `/etc/systemd/journald.conf.d/99-infra-kit-limits.conf` (**`SystemMaxUse=500M`**, **`MaxRetentionSec=1month`**, **`Compress=yes`**), lalu langsung menjalankan `journalctl --vacuum-size=500M --vacuum-time=30d`.
- Menginstal `logrotate` lintas **6 family induk Linux**, mengaktifkan `compress` di `/etc/logrotate.conf`, serta menyalakan `logrotate.timer` (systemd) atau `crond` (Alpine).
- Self-test status `systemd-journald`, `journalctl --disk-usage`, dan `logrotate --version` dengan ringkasan `[LOG LIMITS REPORT]` di terminal.
- **Variabel penting:** `journald_system_max_use: "500M"`, `journald_runtime_max_use: "100M"`, `journald_system_max_file_size: "50M"`, `journald_max_retention_sec: "1month"`, `journald_compress: "yes"`.

### 11. `playbooks/11-hostname-ulimit.yml`
- **Hostname (Opsional):** Secara default **tidak mengubah hostname bawaan VPS** (`manage_hostname: false`). Jika ingin menyamakan hostname OS dengan `inventory_hostname` dan memperbarui `/etc/hosts`, jalankan dengan `-e "manage_hostname=true"`. Validasi mencegah `target_hostname` berupa IP mentah.
- **Open Files (`ulimit` / `nofile`):** Mengatur batas **`65535`** (soft & hard) di PAM (`/etc/security/limits.d/99-infra-kit-nofile.conf`), `systemd` (`DefaultLimitNOFILE=65535:65535` + `daemon-reexec`), dan Alpine OpenRC (`/etc/rc.conf` `rc_ulimit`).
- Self-test hostname, drop-in PAM, dan `DefaultLimitNOFILE` systemd dengan ringkasan `[HOSTNAME & ULIMIT REPORT]` di terminal.
- **Variabel penting:** `manage_hostname: false`, `target_hostname: "{{ inventory_hostname }}"`, `ulimit_nofile_soft: 65535`, `ulimit_nofile_hard: 65535`.

### 12. `playbooks/12-qemu-guest-agent.yml`
- Mendeteksi otomatis apakah host berjalan sebagai VM **KVM/QEMU** (`ansible_virtualization_type` atau keberadaan channel `/dev/virtio-ports/org.qemu.guest_agent.0`).
- Mendukung seluruh **6 family induk Linux** (`qemu-guest-agent` di Debian/RedHat/SUSE/Arch/Alpine dan `app-emulation/qemu-guest-agent` di Gentoo).
- Menangani unit systemd bertipe `static` (udev-activated) di Debian/Ubuntu agar tidak gagal saat `enable`.
- Self-test binary `qemu-ga --version`, status service, dan ringkasan `[QEMU-GA REPORT]` di terminal.
- **Variabel penting:** `qemu_guest_agent_force_install: false` (aktifkan dengan `-e "qemu_guest_agent_force_install=true"` untuk persiapan golden image/template).
- **Tag pada `site.yml`:** `qemu-guest-agent`.

### 13. `playbooks/13-prometheus.yml`
- Memasang **Prometheus 3.13 LTS** (`3.13.7`) dan opsional **Node Exporter** (`1.13.1`) dari rilis binary resmi GitHub sehingga seragam di seluruh **6 family induk Linux** (`x86_64`/`aarch64`/`armv7l`), mendukung **systemd** (dengan sandboxing `NoNewPrivileges`, `ProtectSystem=strict`, `ProtectHome=true`) dan **OpenRC**.
- Tidak merujuk `consoles/`/`console_libraries/` maupun flag `--web.console.*` karena telah dihapus di Prometheus 3.x.
- Validasi konfigurasi otomatis menggunakan `promtool check config /etc/prometheus/prometheus.yml`.
- **Default aman:** bind ke `127.0.0.1` (`9090` & `9100`) dan tidak mengubah aturan firewall. Override dengan `-e "prometheus_bind_host=0.0.0.0 prometheus_open_firewall=true"` (atau `node_exporter_bind_host` / `node_exporter_open_firewall`) bila perlu akses langsung.
- Self-test endpoint `/-/ready`, `/api/v1/targets`, dan `/metrics` Node Exporter serta ringkasan `[PROMETHEUS REPORT]` di terminal.
- **Variabel penting:** `target_hosts`, `prometheus_version: "3.13.7"`, `node_exporter_version: "1.13.1"`, `prometheus_install_node_exporter: true`, `prometheus_bind_host: "127.0.0.1"`, `prometheus_port: 9090`, `node_exporter_bind_host: "127.0.0.1"`, `node_exporter_port: 9100`, `prometheus_retention_time: "30d"`, `prometheus_scrape_interval: "15s"`, `prometheus_evaluation_interval: "15s"`, `prometheus_node_exporter_targets: ["127.0.0.1:9100"]`, `prometheus_open_firewall: false`, `node_exporter_open_firewall: false`.
- **Tag pada `site.yml`:** `monitoring`, `prometheus`.

### 14. `playbooks/14-grafana.yml`
- Memasang **Grafana OSS** (`grafana`) di seluruh **6 family induk Linux**:
  - **Debian/Ubuntu:** repo resmi `https://apt.grafana.com` dengan GPG key di `/etc/apt/keyrings/grafana.gpg`.
  - **RedHat/SUSE:** repo resmi `https://rpm.grafana.com` dengan GPG key resmi.
  - **Archlinux / Alpine / Gentoo:** paket repositori native (`grafana` / `www-apps/grafana-bin`).
- Melakukan hardening `grafana.ini` (`allow_sign_up = false`, `disable_gravatar = true`, analytics nonaktif) dan auto-provisioning datasource **Prometheus** (`http://127.0.0.1:9090`) di `/etc/grafana/provisioning/datasources/infra-kit-prometheus.yml`.
- **Default aman:** bind ke `127.0.0.1:3000` dan tidak mengubah aturan firewall.
- Self-test endpoint `/api/health` (verifikasi HTTP 200 & `database: ok`) dan file datasource, lalu menampilkan `[GRAFANA REPORT]` di terminal.
- **Variabel penting:** `target_hosts`, `grafana_edition: "grafana"`, `grafana_http_addr: "127.0.0.1"`, `grafana_http_port: 3000`, `grafana_domain`, `grafana_admin_user: "admin"`, `grafana_admin_password: ""` (opsional, diproteksi `no_log`; jika kosong memakai default `admin` hingga diganti saat login pertama), `grafana_allow_sign_up: false`, `grafana_disable_gravatar: true`, `grafana_provision_prometheus: true`, `grafana_prometheus_url: "http://127.0.0.1:9090"`, `grafana_open_firewall: false`.
- **Tag pada `site.yml`:** `monitoring`, `grafana`.

### 15. `playbooks/15-auditd.yml`
- Menginstal **Auditd** (`auditd` / `audit` / `sys-process/audit`) di seluruh **6 family induk Linux**.
- Mengatur batas ukuran log pada `/etc/audit/auditd.conf` (**`max_log_file = 50` MB**, **`num_logs = 5`**, **`max_log_file_action = ROTATE`**, serta `SUSPEND` saat disk penuh agar server tidak halt).
- Menerapkan **CIS Baseline Audit Rules** di `/etc/audit/rules.d/99-infra-kit-cis.rules` (memantau perubahan `/etc/passwd`, `/etc/group`, `/etc/shadow`, `/etc/gshadow`, `/etc/sudoers`, `/etc/ssh/sshd_config`, `/etc/localtime`, log login/logout `wtmp`/`btmp`/`lastlog`, pemuatan modul kernel `insmod`/`rmmod`/`modprobe`, dan eksekusi `sudo`/`su`), lalu memuat rule via `augenrules --load`.
- Self-test via `auditctl -s`, `auditctl -l`, dan status service, lalu menampilkan `[AUDITD REPORT]` di terminal.
- **Variabel penting:** `auditd_max_log_file_mb: 50`, `auditd_num_logs: 5`, `auditd_max_log_file_action: "ROTATE"`, `auditd_space_left_action: "SYSLOG"`, `auditd_admin_space_left_action: "SUSPEND"`, `auditd_disk_full_action: "SUSPEND"`, `auditd_disk_error_action: "SUSPEND"`.
- **Tag pada `site.yml`:** `security`, `auditd`.

### 16. `playbooks/16-mac-security.yml`
- Menegakkan **Mandatory Access Control (MAC)**:
  - **RedHat Family (SELinux):** Mengatur `SELINUX=enforcing` (`targeted`) di `/etc/selinux/config` dan memastikan port SSH `20022` berlabel `ssh_port_t`. Jika mode runtime sebelumnya `Permissive`, langsung mengaktifkan `Enforcing` via `setenforce 1`; jika sebelumnya `Disabled`, **tidak memaksa reboot** (aktif pada reboot terjadwal berikutnya).
  - **Debian & SUSE Families (AppArmor):** Menginstal `apparmor` & `apparmor-utils`, mengaktifkan service `apparmor` bila modul kernel tersedia, dan memverifikasi profil via `aa-status`.
  - **Archlinux / Alpine / Gentoo:** Memeriksa status kernel LSM (`/sys/kernel/security/lsm`) secara non-destruktif.
- Self-test status enforcement dan ringkasan `[MAC REPORT]` di terminal.
- **Variabel penting:** `mac_selinux_mode: "enforcing"`, `mac_selinux_policy: "targeted"`, `mac_ssh_port: 20022`, `mac_apparmor_enforce_profiles: []`.
- **Tag pada `site.yml`:** `security`, `mac`.

### 17. `playbooks/17-docker.yml` *(Opt-in)*
- Memasang **Docker Engine**, **containerd**, **Buildx**, dan **Docker Compose Plugin** dari repositori resmi di seluruh **6 family induk Linux** (GPG key di `/etc/apt/keyrings/docker.gpg` pada Debian/Ubuntu).
- Mengonfigurasi `/etc/docker/daemon.json` dengan rotasi log (`max-size: 50m`, `max-file: 3`) dan memasukkan user non-root (`nafi`) ke grup `docker` jika ada di host.
- Self-test `docker --version`, `docker compose version`, dan `docker info` (`[DOCKER REPORT]`).
- **Variabel penting:** `target_hosts`, `docker_users: ["nafi"]`, `docker_log_max_size: "50m"`, `docker_log_max_file: "3"`, `docker_live_restore: true`, `docker_daemon_extra_config: {}`.
- **Tag pada `site.yml`:** `never`, `docker`.

### 18. `playbooks/18-docker-swarm.yml` *(Opt-in)*
- Menginisialisasi dan menggabungkan cluster **Docker Swarm** (mendukung multi-node lewat `[swarm_managers]` & `[swarm_workers]` maupun single-node fallback).
- Otomatis menonaktifkan `live-restore` pada `/etc/docker/daemon.json` bila aktif (karena tidak kompatibel dengan Swarm) dan otomatis membuka port wajib Swarm (**`2377/tcp`**, **`7946/tcp+udp`**, **`4789/udp`**) di firewall aktif (`ufw`/`firewalld`/`nftables`).
- Mengambil dan menggunakan join token dengan proteksi `no_log: true`.
- Self-test `Swarm.LocalNodeState == active` & `docker node ls` (`[DOCKER SWARM REPORT]`).
- **Variabel penting:** `target_hosts`, `swarm_advertise_addr`, `swarm_listen_addr: "0.0.0.0:2377"`, `swarm_open_firewall: true`, `swarm_manager_group: "swarm_managers"`, `swarm_worker_group: "swarm_workers"`.
- **Tag pada `site.yml`:** `never`, `docker-swarm`.

### 19. `playbooks/19-portainer.yml` *(Opt-in)*
- Memasang **Portainer CE** (`portainer/portainer-ce:lts`) secara otomatis menyesuaikan mode **Standalone** atau **Swarm** (`portainer_mode: "auto"`, dilengkapi `portainer/agent:lts` di mode Swarm).
- **Default aman:** UI HTTPS (`9443`) dibatasi ke `127.0.0.1` dan firewall tidak dibuka otomatis (pada mode Swarm juga memasang guard `DOCKER-USER`/`INPUT` non-loopback). Override dengan `-e "portainer_bind_host=0.0.0.0 portainer_open_firewall=true"` bila perlu akses langsung.
- Self-test API HTTPS `/api/system/status` (`[PORTAINER REPORT]`).
- **Variabel penting:** `target_hosts`, `portainer_mode: "auto"`, `portainer_image: "portainer/portainer-ce:lts"`, `portainer_agent_image: "portainer/agent:lts"`, `portainer_bind_host: "127.0.0.1"`, `portainer_https_port: 9443`, `portainer_enable_edge: false`, `portainer_edge_port: 8000`, `portainer_open_firewall: false`.
- **Tag pada `site.yml`:** `never`, `portainer`.

### 20. `playbooks/20-dokploy.yml` *(Opt-in)*
- Memasang **Dokploy PaaS** secara idempoten (untuk OS family `Debian`/`RedHat` pada arsitektur `x86_64`/`aarch64`), lengkap dengan **deteksi konflik port** `80`, `443`, dan `3000` sebelum instalasi.
- **Default aman:** port UI `3000` dilindungi dari akses non-loopback (`dokploy_bind_host: "127.0.0.1"`, `dokploy_open_firewall: false`) agar diakses melalui SSH tunnel atau domain reverse proxy.
- Self-test `docker service ls` & kesiapan HTTP port `3000` (`[DOKPLOY REPORT]`).
- **Variabel penting:** `target_hosts`, `dokploy_version: "latest"`, `dokploy_advertise_addr`, `dokploy_bind_host: "127.0.0.1"`, `dokploy_port: 3000`, `dokploy_open_firewall: false`, `dokploy_skip_conflict_check: false`.
- **Tag pada `site.yml`:** `never`, `dokploy`.

### 21. `playbooks/21-aapanel.yml` *(Opt-in)*
- Memasang **aaPanel** secara *unattended* pada VPS bersih dengan **validasi OS resmi** (`Ubuntu 20/22/24/26`, `Debian 11/12/13`, `AlmaLinux/Rocky/RHEL/CentOS 8/9/10`) dan **guard anti-bentrok** (menolak jika Nginx, Apache, OpenLiteSpeed, CyberPanel, Dokploy, atau port `80/443` sudah terpakai).
- Mendukung konfigurasi username/password opsional melalui `-e` atau Vault (`no_log: true`), tanpa pernah mencetak password ke output Ansible.
- Self-test binary `BT-Panel`, status service `bt`, dan URL akses ter-sanitasi (`[AAPANEL REPORT]`).
- **Variabel penting:** `target_hosts`, `aapanel_admin_user: ""`, `aapanel_admin_password: ""`, `aapanel_open_firewall: false`, `aapanel_skip_conflict_check: false`.
- **Tag pada `site.yml`:** `never`, `aapanel`.

### 22. `playbooks/22-cyberpanel.yml` *(Opt-in)*
- Memasang **CyberPanel (OpenLiteSpeed)** secara *unattended* pada VPS bersih dengan **validasi OS resmi** (`Ubuntu 20/22/24`, `AlmaLinux/Rocky/RHEL 8/9`, `CloudLinux 8` — otomatis menolak Debian/Arch/Alpine/Gentoo/SUSE) dan **guard anti-bentrok**.
- Secara default menggunakan opsi `-p r` (password acak aman tersimpan di `/root/.litespeed_password` pada server) atau override aman melalui `-e "cyberpanel_admin_password=..."` (`no_log: true`).
- Self-test service `lscpd` + `lshttpd`/`lsws` dan endpoint HTTPS port `8090` (`[CYBERPANEL REPORT]`).
- **Variabel penting:** `target_hosts`, `cyberpanel_webserver: "ols"`, `cyberpanel_install_full_services: "y"`, `cyberpanel_remote_mysql: "n"`, `cyberpanel_install_memcached: "y"`, `cyberpanel_install_redis: "y"`, `cyberpanel_admin_email: "admin@cyberpanel.net"`, `cyberpanel_admin_password: ""`, `cyberpanel_port: 8090`, `cyberpanel_open_firewall: false`, `cyberpanel_skip_conflict_check: false`.
- **Tag pada `site.yml`:** `never`, `cyberpanel`.

---

## Cara Menjalankan & Memantau Feedback Terminal

Masuk ke folder `Ansible/`, salin `inventory.ini.example` menjadi `inventory.ini`, lalu sesuaikan IP, `ansible_user`, dan key SSH Anda:

```bash
cd Ansible
cp inventory.ini.example inventory.ini
```

### Menjalankan Semua Tahap Sekaligus (`site.yml`)
```bash
# Menggunakan extra-vars untuk password user utama pada Stage 2
ansible-playbook site.yml -e "primary_user_password=<PASSWORD_KUAT>"

# Atau menggunakan file terenkripsi Ansible Vault
ansible-playbook site.yml -e @secrets.yml --ask-vault-pass
```

> **Catatan Pasca-Stage 2:** Setelah Stage 2 selesai, port SSH berubah dari `22` ke `20022` dan login `root` dikunci. Untuk eksekusi ulang berikutnya, atur `ansible_port=20022` dan `ansible_user=nafi` di `inventory.ini`.

### Menjalankan Secara Terpisah atau Berdasarkan Tag
```bash
# Hanya update OS (dengan dry-run terlebih dahulu jika perlu)
ansible-playbook playbooks/01-update-linux.yml --check
ansible-playbook playbooks/01-update-linux.yml

# Hanya konfigurasi timezone, user, dan SSH hardening
ansible-playbook playbooks/02-system-hardening.yml -e "primary_user_password=<PASSWORD_KUAT>"

# Sinkronkan hostname OS ke nama host di inventory (opsional, default nonaktif)
ansible-playbook playbooks/11-hostname-ulimit.yml -e "manage_hostname=true"

# Hanya QEMU Guest Agent (tambahkan -e qemu_guest_agent_force_install=true bila untuk template)
ansible-playbook playbooks/12-qemu-guest-agent.yml
ansible-playbook site.yml --tags qemu-guest-agent

# Hanya Prometheus & Grafana (atau lewati monitoring)
ansible-playbook playbooks/13-prometheus.yml
ansible-playbook playbooks/14-grafana.yml
ansible-playbook site.yml --tags monitoring
ansible-playbook site.yml --tags prometheus
ansible-playbook site.yml --tags grafana
ansible-playbook site.yml --skip-tags monitoring

# Hanya Auditd dan Mandatory Access Control (SELinux / AppArmor)
ansible-playbook playbooks/15-auditd.yml
ansible-playbook playbooks/16-mac-security.yml
ansible-playbook site.yml --tags security

# Instalasi modular opsional (pilih salah satu sesuai kebutuhan server)
ansible-playbook playbooks/17-docker.yml
ansible-playbook playbooks/18-docker-swarm.yml
ansible-playbook playbooks/19-portainer.yml
ansible-playbook playbooks/20-dokploy.yml
ansible-playbook playbooks/21-aapanel.yml
ansible-playbook playbooks/22-cyberpanel.yml

# Atau panggil langsung melalui site.yml menggunakan tag opt-in
ansible-playbook site.yml --tags docker,docker-swarm,portainer
ansible-playbook site.yml --tags dokploy
ansible-playbook site.yml --tags aapanel
ansible-playbook site.yml --tags cyberpanel
```

### Mengakses Layanan Internal via SSH Port Forwarding
Karena default layanan internal (`Grafana`, `Prometheus`, `Portainer`, `Dokploy`) hanya dibuka pada `127.0.0.1`, gunakan SSH tunnel dari mesin lokal:

```bash
ssh -p 20022 -L 3000:127.0.0.1:3000 -L 9090:127.0.0.1:9090 -L 9443:127.0.0.1:9443 nafi@<SERVER_IP>
```

Setelah tunnel aktif, buka:
- **Grafana / Dokploy:** `http://127.0.0.1:3000`
- **Prometheus:** `http://127.0.0.1:9090`
- **Portainer CE (HTTPS):** `https://127.0.0.1:9443`

### Output & Self-Test Otomatis di Terminal
`ansible.cfg` sudah mengaktifkan `stdout_callback = yaml` serta `profile_tasks` dan `timer`. Seluruh 22 playbook menjalankan **Self-Test (`assert` + `debug`)** di akhir eksekusi sehingga hasil verifikasi langsung terlihat di terminal:
1. **`[UPDATE RESULT]`**: Hostname, OS & versi, kernel aktif, status update, dan status perlu reboot atau tidak.
2. **`[HARDENING REPORT]`**:
   - `Test 1`: Verifikasi `date +"%Z %z"` bernilai `WIB +0700`.
   - `Test 2`: Verifikasi `id nafi` terdaftar di grup `sudo`/`wheel`.
   - `Test 3`: Verifikasi konfigurasi aktif `sshd -T` (`port 20022`, tidak ada `port 22`, `permitrootlogin no`, `pubkeyauthentication yes`, `passwordauthentication yes`, `maxauthtries 3`, `x11forwarding no`, `allowtcpforwarding yes`, dan `allowusers`), ditambah hasil `[SSH PORT TEST 1]` (port `20022` dapat diakses) dan `[SSH PORT TEST 2]` (port `22` tidak dapat diakses).
3. **`[FAIL2BAN REPORT]`**: Port SSH yang dipantau (`maxretry`, `bantime`), daftar jail aktif (`fail2ban-client status`), dan status jail `sshd`.
4. **`[UNATTENDED-UPGRADES]`**: OS family, status `auto_reboot_on_security_update`, serta status layanan/timer/cron auto-update keamanan.
5. **`[TOOLS REPORT]`**: Identitas host/OS dan hasil verifikasi binary tiap tool monitoring (`htop`, `ncdu`, `btop`, `iotop`, `nethogs`, `duf`, `sysstat`).
6. **`[FIREWALL REPORT]`**: Backend firewall (`ufw`/`firewalld`/`nftables`), kebijakan *default-deny*, daftar port TCP/UDP yang dibuka, serta output aturan aktif.
7. **`[NTP REPORT]`**: Path konfigurasi Chrony, waktu sistem terbaru, output `chronyc tracking`, dan `chronyc sources`.
8. **`[SYSCTL REPORT]`**: Versi kernel, status TCP BBR (`AKTIF` / `FALLBACK`), serta nilai parameter `sysctl` yang terverifikasi.
9. **`[SWAP & MEMORY REPORT]`**: Tipe root filesystem, aksi swapfile (`DIBUAT BARU` / `DIPERTAHANKAN` / `DILEWATI`), nilai `vm.swappiness`/`vm.vfs_cache_pressure`, `swapon --show`, dan `free -h`.
10. **`[LOG LIMITS REPORT]`**: Konfigurasi `SystemMaxUse`/`MaxRetentionSec`/`Compress`, penggunaan disk `journalctl --disk-usage`, dan versi `logrotate`.
11. **`[HOSTNAME & ULIMIT REPORT]`**: Hostname OS aktif, kebijakan hostname (`DIPERTAHANKAN` / `DIUBAH`), batas PAM `nofile`, dan `DefaultLimitNOFILE` systemd/OpenRC.
12. **`[QEMU-GA REPORT]`**: Tipe virtualisasi, ketersediaan channel virtio-serial, status instalasi/lewati, versi binary `qemu-ga`, dan status service.
13. **`[PROMETHEUS REPORT]`**: Versi & arsitektur Prometheus, URL listen, retensi TSDB, hasil `promtool check config`, jumlah target aktif, status Node Exporter, dan status port firewall.
14. **`[GRAFANA REPORT]`**: Versi Grafana, status database (`ok`), URL listen, lokasi `grafana.ini`, URL datasource Prometheus yang diprovisioning, dan status port firewall.
15. **`[AUDITD REPORT]`**: Batas log (`50 MB x 5`), status service `auditd`, jumlah rule CIS yang termuat (`auditctl -l`), dan status kernel audit (`auditctl -s`).
16. **`[MAC REPORT]`**: Engine MAC (`SELinux` / `AppArmor` / `LSM Check`), daftar kernel LSM aktif, serta status mode runtime & konfigurasi persisten.
17. **`[DOCKER REPORT]`**: Versi Docker Engine, versi Docker Compose, info driver storage/cgroup, daftar user grup `docker`, dan konfigurasi rotasi log.
18. **`[DOCKER SWARM REPORT]`**: Peran node (`Primary Manager`/`Manager`/`Worker`), `advertise_addr`, status Swarm aktif, status port firewall Swarm, dan daftar node (`docker node ls`).
19. **`[PORTAINER REPORT]`**: Mode deployment (`STANDALONE`/`SWARM`), image, versi API Portainer, URL listen HTTPS (`9443`), dan status firewall.
20. **`[DOKPLOY REPORT]`**: `advertise_addr`, status HTTP UI (`3000`), status guard firewall/localhost, dan daftar layanan Swarm `dokploy`.
21. **`[AAPANEL REPORT]`**: Port panel terdeteksi, status layanan `bt`, serta info URL akses tanpa mengekspos password.
22. **`[CYBERPANEL REPORT]`**: Status OpenLiteSpeed (`lscpd` + `lshttpd`/`lsws`), URL HTTPS (`8090`), status kredensial, dan status firewall.

---

## Lisensi

Repositori ini dilisensikan di bawah **MIT License** — lihat file [LICENSE](LICENSE) untuk detail lengkap. Copyright (c) 2026 Faishal Nafi'.
