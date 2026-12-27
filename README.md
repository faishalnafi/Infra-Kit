# Infra-Kit
Reusable Infrastructure as Code (IaC) templates, automation playbooks, container stacks, and server configuration blueprints.

---

## Struktur Repositori

```text
Infra-Kit/
├── AI-Infra/                         # Blueprint infrastruktur AI/LLM & inference stack
├── Ansible/                          # Playbook automasi server Linux modular (Stage 1 s.d. Stage 25)
│   ├── ansible.cfg                   # Konfigurasi global Ansible, output YAML & timer
│   ├── inventory.ini.example         # Template daftar host & kredensial SSH
│   ├── group_vars/                   # Variabel bersama lintas seluruh playbook (all.yml)
│   ├── site.yml                      # Master playbook (orkestrasi Stage 1 s.d. Stage 25)
│   └── playbooks/                    # Playbook atomik (1 playbook = 1 perintah/kesatuan utuh)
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

### Ringkasan `Ansible/group_vars/all.yml`
Menjadi **sumber kebenaran tunggal (*single source of truth*)** untuk variabel lintas playbook agar tidak ada konfigurasi atau nilai default ganda:
- `supported_os_families` — Daftar 6 family induk Linux yang didukung.
- `target_timezone`, `primary_user`, `primary_user_password`, `primary_user_ssh_pubkey`, `allowed_login_users` — Konfigurasi waktu, akun admin, dan whitelist login.
- `ssh_target_port` (`20022`), `ssh_max_auth_tries`, `ssh_login_grace_time`, `ssh_client_alive_interval`, `ssh_client_alive_count_max`, `ssh_allow_tcp_forwarding`, `ssh_password_authentication` — Parameter SSH hardening terpusat.
- `site_manage_hostname: false` — Mengontrol apakah eksekusi penuh `site.yml` ikut mengubah hostname VPS (eksekusi mandiri `06-set-hostname.yml` tetap langsung aktif).
- `prometheus_version`, `prometheus_bind_host`, `prometheus_port`, `node_exporter_version`, `node_exporter_bind_host`, `node_exporter_port`, `grafana_http_addr`, `grafana_http_port`, `grafana_prometheus_url` — Versi, port, dan bind loopback aman untuk stack observabilitas.
- `firewall_ssh_port`, `firewall_enable_web_ports`, `firewall_open_prometheus`, `firewall_open_node_exporter`, `firewall_open_grafana`, `firewall_extra_tcp_ports`, `firewall_extra_udp_ports` — Pengaturan port firewall terpusat.

### Ringkasan `Ansible/inventory.ini.example`
Template inventory menyediakan struktur grup berikut:
- `[debian]` dan `[redhat]` — Contoh pengelompokan host berdasarkan family OS.
- `[linux:children]` — Grup induk yang menggabungkan `debian` dan `redhat`.
- `[linux:vars]` — Variabel koneksi bersama (`ansible_user` dan `ansible_ssh_private_key_file`).
- `[monitoring]` *(opsional, dalam komentar)* — Menentukan host khusus untuk **Stage 18 (Prometheus Server)** dan **Stage 19 (Grafana)**. **Stage 17 (Node Exporter)** tetap dipasang pada seluruh host agar seluruh armada server dapat dipantau. Jika grup `[monitoring]` tidak didefinisikan atau dikosongkan, `site.yml` akan memasang Prometheus dan Grafana pada seluruh host yang ditargetkan.

---

## Struktur Modular Ansible (1 Playbook = 1 Perintah)

Setiap playbook didesain sebagai **1 kesatuan perintah utuh** tanpa tugas ganda maupun duplikasi aksi lintas file, dan dapat dijalankan **mandiri** maupun berurutan melalui **master playbook (`site.yml`)**:

```text
Ansible/
├── ansible.cfg                           # Konfigurasi global + output YAML & timer
├── inventory.ini.example                 # Contoh daftar host & kredensial SSH
├── group_vars/
│   └── all.yml                           # Variabel default bersama (single source of truth)
├── site.yml                              # Master playbook (orkestrasi Stage 1 s.d. Stage 25)
└── playbooks/
    ├── 01-update-linux.yml               # Stage 1:  Update paket seluruh family induk Linux
    ├── 02-epel-repo.yml                  # Stage 2:  Aktifkan EPEL & CRB/PowerTools (RedHat non-Fedora)
    ├── 03-unattended-upgrades.yml        # Stage 3:  Auto-update keamanan (Unattended Upgrades)
    ├── 04-set-timezone.yml               # Stage 4:  Atur zona waktu sistem ke WIB (Asia/Jakarta)
    ├── 05-ntp-chrony.yml                 # Stage 5:  Sinkronisasi waktu NTP menggunakan Chrony
    ├── 06-set-hostname.yml               # Stage 6:  Atur OS hostname & /etc/hosts (+ guard cloud-init)
    ├── 07-create-sudo-user.yml           # Stage 7:  Buat user utama (nafi) + sudo/wheel + SSH key
    ├── 08-install-monitoring-tools.yml   # Stage 8:  Instal 7 CLI tools + konfigurasi daemon sysstat
    ├── 09-kernel-bbr.yml                 # Stage 9:  Aktifkan modul kernel tcp_bbr & congestion control BBR
    ├── 10-kernel-sysctl-hardening.yml    # Stage 10: Hardening kernel & network stack (sysctl)
    ├── 11-swapfile.yml                   # Stage 11: Buat & aktifkan emergency /swapfile + /etc/fstab
    ├── 12-vm-memory-sysctl.yml           # Stage 12: Tuning VM memory (swappiness & vfs_cache_pressure)
    ├── 13-journald-limits.yml            # Stage 13: Batas ukuran & retensi systemd-journald
    ├── 14-logrotate.yml                  # Stage 14: Instalasi & konfigurasi logrotate + kompresi
    ├── 15-ulimit-nofile.yml              # Stage 15: Batas open files (PAM, systemd, OpenRC, fs.file-max)
    ├── 16-qemu-guest-agent.yml           # Stage 16: Instalasi & aktivasi QEMU Guest Agent (VM KVM/QEMU)
    ├── 17-node-exporter.yml              # Stage 17: Instalasi & aktivasi Prometheus Node Exporter
    ├── 18-prometheus.yml                 # Stage 18: Instalasi & konfigurasi Prometheus Server 3.x
    ├── 19-grafana.yml                    # Stage 19: Instalasi & konfigurasi Grafana OSS + datasource
    ├── 20-auditd.yml                     # Stage 20: Audit log sistem (auditd) & CIS baseline rules
    ├── 21-mac-security.yml               # Stage 21: Mandatory Access Control (SELinux & ssh_port_t / AppArmor)
    ├── 22-firewall.yml                   # Stage 22: Host firewall terpusat default-deny (ufw/firewalld/nftables)
    ├── 23-fail2ban.yml                   # Stage 23: Instalasi & konfigurasi Fail2ban (banaction adaptif)
    ├── 24-lock-unauthorized-users.yml    # Stage 24: Kunci root & user non-whitelist (dengan guard sesi aktif)
    └── 25-ssh-hardening.yml              # Stage 25: CIS SSH hardening & migrasi port aman (22 -> 20022)
```

---

## 6 Family Induk Linux yang Didukung

Seluruh playbook mendeteksi `ansible_os_family` dan `ansible_service_mgr` (`systemd` vs `OpenRC`) secara otomatis untuk 6 family induk utama Linux:

| No | OS Family (`ansible_os_family`) | Contoh Distribusi | Package Manager |
| :--- | :--- | :--- | :--- |
| 1 | **Debian** | Debian, Ubuntu, Linux Mint, Kali, Pop!_OS | `apt` |
| 2 | **RedHat** | RHEL, Rocky Linux, AlmaLinux, CentOS, Fedora, Oracle Linux | `dnf` / `dnf5` / `yum` |
| 3 | **Suse** | SLES, openSUSE Leap, openSUSE Tumbleweed | `zypper` |
| 4 | **Archlinux** | Arch Linux, Manjaro, EndeavourOS | `pacman` |
| 5 | **Alpine** | Alpine Linux | `apk` |
| 6 | **Gentoo** | Gentoo, Funtoo | `emerge` (Portage) |

---

## Rincian Fitur & Variabel Penting per Playbook

### 1. `playbooks/01-update-linux.yml`
- Validasi OS family, update & upgrade seluruh paket lintas 6 family Linux.
- Pada RedHat, memastikan helper `dnf-utils`/`yum-utils` tersedia agar `needs-restarting -r` akurat; pada Alpine/Gentoo mendeteksi perubahan direktori modul kernel di `/lib/modules/<kernel>`.
- **Variabel:** `apt_upgrade_type: "safe"`, `auto_reboot: false`, `reboot_timeout: 300`.

### 2. `playbooks/02-epel-repo.yml`
- Khusus family RedHat (selain Fedora): menginstal `epel-release` dan mengaktifkan repo `crb`/`powertools` bila tersedia.
- Dijalankan terpusat agar tidak ada duplikasi instalasi EPEL di playbook lain.
- **Variabel:** `epel_enable_crb: true`.

### 3. `playbooks/03-unattended-upgrades.yml`
- Mengaktifkan pembaruan keamanan otomatis: `unattended-upgrades` + `apt-daily*.timer` (Debian), `dnf-automatic` / `dnf5-automatic` / `yum-cron` (RedHat), timer `zypper patch --category security` (SUSE), dan `/etc/periodic/daily/infra-kit-security-update` + `crond` (Alpine).
- Memverifikasi status aktif timer/service/cron dengan `assert` pada seluruh OS yang mendukung.
- **Variabel:** `auto_reboot_on_security_update: false`, `auto_reboot_time: "03:00"`.

### 4. `playbooks/04-set-timezone.yml`
- Menginstal `tzdata`, memvalidasi `/usr/share/zoneinfo/<target_timezone>`, dan mengatur zona waktu ke **WIB (`Asia/Jakarta`)** secara idempoten (mengubah hanya jika belum sesuai).
- **Variabel:** `target_timezone: "Asia/Jakarta"` (di `group_vars/all.yml`).

### 5. `playbooks/05-ntp-chrony.yml`
- Menghentikan/menonaktifkan NTP daemon yang berpotensi bentrok (`systemd-timesyncd`, `ntpd`), memasang `chrony` (+ `chrony-openrc` di Alpine), menjaga kepemilikan `/var/lib/chrony` (`_chrony`/`chrony`), dan mengonfigurasi pool NTP Indonesia (`0..3.id.pool.ntp.org`) dengan fallback `time.cloudflare.com` & `time.google.com`.
- **Variabel:** `ntp_pools`, `ntp_fallback_servers`.

### 6. `playbooks/06-set-hostname.yml`
- Mengatur OS hostname (`hostnamectl` / `/etc/hostname`), menambahkan proteksi `/etc/cloud/cloud.cfg.d/99-infra-kit-preserve-hostname.cfg` agar tidak di-reset `cloud-init` saat reboot, serta memperbarui entri `127.0.1.1` di `/etc/hosts`.
- Saat dijalankan langsung secara mandiri, aktif secara default (`manage_hostname: true`); saat dipanggil melalui `site.yml`, dikontrol oleh `site_manage_hostname: false` (ubah dengan `-e "site_manage_hostname=true"`).
- **Variabel:** `manage_hostname`, `target_hostname: "{{ inventory_hostname }}"`.

### 7. `playbooks/07-create-sudo-user.yml`
- Memastikan `sudo` terpasang, menyiapkan grup `sudo` (Debian) atau `wheel` (non-Debian dengan validasi `visudo -cf`), membuat user `primary_user` (`nafi`), mengatur hash password SHA-512 secara idempoten, dan opsional menanam SSH public key (`primary_user_ssh_pubkey`).
- Memverifikasi `id` dan `sudo -l -U` dalam self-test.
- **Variabel wajib:** `primary_user_password` (pass via `-e` atau Ansible Vault); opsional `primary_user`, `primary_user_ssh_pubkey`.

### 8. `playbooks/08-install-monitoring-tools.yml`
- Satu kesatuan instalasi **7 CLI diagnostic tools** (`htop`, `ncdu`, `iotop`, `nethogs`, `sysstat`, serta `btop` dan `duf`) lengkap dengan konfigurasi kolektor daemon **`sysstat` (`sar`)** di `/etc/default/sysstat` (Debian), `sysstat`/`sysstat-collect.timer` (systemd), maupun `/etc/periodic/15min/sysstat` & `daily/sysstat` + `crond` (Alpine).
- Pada RedHat (non-Fedora), memverifikasi prasyarat EPEL sudah aktif (`02-epel-repo.yml`).
- Menggunakan mapping paket Gentoo yang eksplisit dan memverifikasi biner inti serta eksekusi `sar 1 1` dengan `assert`.
- **Variabel:** `monitoring_core_tools`, `monitoring_extra_tools`, `monitoring_tools_strict: false`.

### 9. `playbooks/09-kernel-bbr.yml`
- Memuat modul kernel `tcp_bbr`, menyimpannya ke `/etc/modules-load.d/infra-kit-bbr.conf`, dan mengaktifkan `net.core.default_qdisc = fq` serta `net.ipv4.tcp_congestion_control = bbr` pada `/etc/sysctl.d/97-infra-kit-bbr.conf` (aman dilewati pada container atau kernel tanpa dukungan BBR).
- **Variabel:** `sysctl_enable_bbr: true`.

### 10. `playbooks/10-kernel-sysctl-hardening.yml`
- Menerapkan hardening kernel & network stack pada `/etc/sysctl.d/99-infra-kit-hardening.conf`: `ip_forward = 1`, `tcp_syncookies = 1`, `rp_filter = 1`, menonaktifkan ICMP redirect & source routing, `randomize_va_space = 2`, `kptr_restrict = 2`, `dmesg_restrict = 1`, `protected_hardlinks/symlinks = 1`, dan `suid_dumpable = 0` (mendeteksi container & mengaktifkan service `sysctl` OpenRC).
- **Variabel:** `sysctl_enable_ip_forward: 1`, `sysctl_disable_ipv6: 0`.

### 11. `playbooks/11-swapfile.yml`
- Mengecek `/proc/swaps` (kompatibel penuh dengan glibc & BusyBox Alpine) dan hanya membuat `/swapfile` (`2048 MB`, aman untuk `ext4`/`xfs`/`btrfs` NoCOW, otomatis melewati container/ZFS) apabila belum ada swap aktif, membersihkan sisa file swap tak valid bila ada, lalu menyimpannya ke `/etc/fstab`.
- **Variabel:** `swap_file_path: "/swapfile"`, `swap_file_size_mb: 2048`.

### 12. `playbooks/12-vm-memory-sysctl.yml`
- Mengatur tuning memori kernel pada `/etc/sysctl.d/98-infra-kit-memory.conf` (`vm.swappiness = 10`, `vm.vfs_cache_pressure = 50`) secara idempoten dengan deteksi container guest.
- **Variabel:** `vm_swappiness: 10`, `vm_vfs_cache_pressure: 50`.

### 13. `playbooks/13-journald-limits.yml`
- Membatasi kapasitas & retensi log `systemd-journald` di `/etc/systemd/journald.conf.d/99-infra-kit-limits.conf` (`SystemMaxUse=500M`, `MaxRetentionSec=1month`, `Compress=yes`) dan menjalankan `journalctl --vacuum-*` (otomatis dilewati dengan rapi pada sistem non-systemd).
- **Variabel:** `journald_system_max_use: "500M"`, `journald_runtime_max_use: "100M"`, `journald_system_max_file_size: "50M"`, `journald_max_retention_sec: "1month"`, `journald_compress: "yes"`.

### 14. `playbooks/14-logrotate.yml`
- Menginstal `logrotate` lintas 6 family OS, mengaktifkan `compress` pada `/etc/logrotate.conf`, mengaktifkan `logrotate.timer` (atau `cron`/`crond` bila timer tidak tersedia), dan memvalidasi sintaks melalui `logrotate -d /etc/logrotate.conf`.

### 15. `playbooks/15-ulimit-nofile.yml`
- Mengatur batas open files (`65535`) pada PAM (`/etc/security/limits.d/99-infra-kit-nofile.conf`), `systemd` (`DefaultLimitNOFILE`, menjaga agar tidak menurunkan hard limit bawaan bila sudah lebih tinggi), OpenRC (`/etc/rc.conf` `rc_ulimit`), serta `fs.file-max` (`2097152`) di `/etc/sysctl.d/96-infra-kit-filemax.conf`.
- **Variabel:** `ulimit_nofile_soft: 65535`, `ulimit_nofile_hard: 65535`, `sysctl_fs_file_max: 2097152`.

### 16. `playbooks/16-qemu-guest-agent.yml`
- Mendeteksi VM **KVM/QEMU** & channel `/dev/virtio-ports/org.qemu.guest_agent.0`, memasang `qemu-guest-agent` (+ `qemu-guest-agent-openrc` di Alpine), serta menangani unit systemd bertipe `static`.
- **Variabel:** `qemu_guest_agent_force_install: false`.

### 17. `playbooks/17-node-exporter.yml`
- Memasang **Prometheus Node Exporter** (`1.13.1`) pada **semua host target** dengan akun sistem terdedikasi `node_exporter`, systemd sandboxing / OpenRC init script, tanpa menyentuh aturan firewall.
- **Variabel:** `node_exporter_version: "1.13.1"`, `node_exporter_bind_host: "127.0.0.1"`, `node_exporter_port: 9100`.

### 18. `playbooks/18-prometheus.yml`
- Memasang **Prometheus 3.13 LTS** (`3.13.7`) + `promtool`, validasi `/etc/prometheus/prometheus.yml` (`promtool check config`), systemd sandboxing / OpenRC init script, tanpa memasang Node Exporter dan tanpa menyentuh aturan firewall.
- **Variabel:** `target_hosts`, `prometheus_version: "3.13.7"`, `prometheus_bind_host: "127.0.0.1"`, `prometheus_port: 9090`, `prometheus_retention_time: "30d"`, `prometheus_scrape_interval: "15s"`, `prometheus_evaluation_interval: "15s"`, `prometheus_node_exporter_targets`.

### 19. `playbooks/19-grafana.yml`
- Memasang **Grafana OSS** dari repositori resmi terverifikasi GPG / paket native (termasuk nama service `grafana` di OpenRC Gentoo/Alpine dan `grafana-server` di systemd), hardening `grafana.ini`, sinkronisasi password admin (`reset-admin-password`) bila DB sudah ada dan `grafana_admin_password` diisi, serta auto-provisioning datasource Prometheus tanpa menyentuh firewall.
- **Variabel:** `target_hosts`, `grafana_edition: "grafana"`, `grafana_http_addr: "127.0.0.1"`, `grafana_http_port: 3000`, `grafana_domain`, `grafana_admin_user: "admin"`, `grafana_admin_password: ""`, `grafana_allow_sign_up: false`, `grafana_disable_gravatar: true`, `grafana_provision_prometheus: true`, `grafana_prometheus_url`.

### 20. `playbooks/20-auditd.yml`
- Memasang **Auditd** (+ `audit-openrc` di Alpine dan `USE_AUGENRULES="yes"` di Gentoo OpenRC), mengatur rotasi log (`50 MB x 5`), dan membangun rule CIS (`/etc/audit/rules.d/99-infra-kit-cis.rules`) secara dinamis hanya untuk path file/direktori yang ada agar `augenrules --load` selalu bersih tanpa error.
- **Variabel:** `auditd_max_log_file_mb: 50`, `auditd_num_logs: 5`, `auditd_max_log_file_action: "ROTATE"`, `auditd_space_left_action: "SYSLOG"`, `auditd_admin_space_left_action: "SUSPEND"`, `auditd_disk_full_action: "SUSPEND"`, `auditd_disk_error_action: "SUSPEND"`.

### 21. `playbooks/21-mac-security.yml`
- Satu-satunya pengatur **Mandatory Access Control**:
  - **RedHat (SELinux):** Memastikan mode `enforcing` (`targeted`), memberi label `ssh_port_t` untuk `ssh_target_port` (`20022`), serta menyiapkan `/.autorelabel` bila beralih dari `Disabled` agar reboot berikutnya aman.
  - **Debian & SUSE (AppArmor):** Memasang & mengaktifkan `apparmor` beserta `aa-status`.
  - **Arch / Alpine / Gentoo:** Memeriksa status `/sys/kernel/security/lsm`.
- **Variabel:** `mac_selinux_mode: "enforcing"`, `mac_selinux_policy: "targeted"`, `ssh_target_port`, `mac_apparmor_enforce_profiles: []`.

### 22. `playbooks/22-firewall.yml`
- **Satu-satunya playbook pengatur host firewall** (*default-deny incoming*, *allow outgoing*) lintas 6 family OS (`ufw`, `firewalld`, dan `nftables` persisten termasuk `/etc/nftables.nft` Alpine serta `rc-service nftables save` Gentoo tanpa `flush ruleset`).
- **Anti-Lockout:** Memeriksa apakah `sshd` saat ini masih listen di port `22`. Jika ya, port `22` dipertahankan sementara di samping `firewall_ssh_port` (`20022`); begitu SSH sudah bermigrasi dari port `22`, rule port `22` otomatis dihapus.
- **Variabel (di `group_vars/all.yml`):** `firewall_ssh_port`, `firewall_enable_web_ports: false` (`80`/`443`), `firewall_open_prometheus: false` (`9090`), `firewall_open_node_exporter: false` (`9100`), `firewall_open_grafana: false` (`3000`), `firewall_extra_tcp_ports: []`, `firewall_extra_udp_ports: []`.

### 23. `playbooks/23-fail2ban.yml`
- Memverifikasi prasyarat EPEL pada RedHat, memasang `fail2ban` (+ `python3-systemd`/`python-systemd` lintas distro systemd, `fail2ban-openrc` + `alpine-sshd` + `/var/log/messages` di Alpine), serta memilih `banaction` adaptif sesuai firewall aktif (`firewallcmd-rich-rules`, `ufw`, `nftables-multiport`, atau `iptables-multiport`).
- **Variabel:** `fail2ban_ssh_port` (default `ssh_target_port`), `fail2ban_bantime: "1h"`, `fail2ban_findtime: "10m"`, `fail2ban_maxretry: 5`, `fail2ban_ignoreip: "127.0.0.1/8 ::1"`.

### 24. `playbooks/24-lock-unauthorized-users.yml`
- Mengunci password `root` dan menonaktifkan login interaktif (`/sbin/nologin`) bagi akun di luar `allowed_login_users`.
- **Guard Anti-Lockout:** Memastikan `primary_user` (`nafi`) sudah ada dengan akses `sudo`/`wheel`, dan secara default tidak menonaktifkan shell user non-root yang sedang dipakai sesi SSH Ansible saat ini (mis. `ubuntu` pada provisioning awal) agar pipeline tidak putus di tengah jalan; jalankan ulang setelah berpindah ke `ansible_user=nafi` atau set `-e "lock_active_ansible_user=true"` untuk menguncinya.
- **Variabel:** `primary_user`, `allowed_login_users`, `lock_active_ansible_user: false`.

### 25. `playbooks/25-ssh-hardening.yml`
- **Preflight Aman (Bebas Duplikasi):** Memastikan `primary_user` ada, port `ssh_target_port` sudah berlabel `ssh_port_t` jika SELinux `Enforcing`, dan diizinkan oleh firewall jika firewall host aktif.
- Menangani `ssh.socket` pada Ubuntu 24.04+ (menonaktifkan socket activation agar `Port` di `sshd_config` otoritatif) dan memastikan `/run/sshd` tersedia sebelum `sshd -t`.
- **Migrasi 3 Tahap Aman (`22` → `20022`):** Membuka `20022` berdampingan dengan `22`, menguji koneksi Ansible nyata (`ping`) di port `20022`, menghapus seluruh konfigurasi `Port 22` (`sshd_config` & `sshd_config.d/*.conf`), memvalidasi `sshd -t` & `sshd -T` dengan CIS hardening (`PermitRootLogin no`, `AllowUsers`, `MaxAuthTries 3`, dll.), me-restart SSH, lalu memverifikasi `20022` aktif dan `22` tertutup.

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
# Menggunakan extra-vars untuk password user utama pada Stage 7
ansible-playbook site.yml -e "primary_user_password=<PASSWORD_KUAT>"

# Atau menggunakan file terenkripsi Ansible Vault
ansible-playbook site.yml -e @secrets.yml --ask-vault-pass

# Contoh mengaktifkan web ports di firewall & sinkronisasi hostname sekaligus
ansible-playbook site.yml -e "primary_user_password=<PASSWORD_KUAT> firewall_enable_web_ports=true site_manage_hostname=true"
```

> **Catatan Pasca-Eksekusi Penuh:**
> 1. Setelah Stage 25 selesai, port SSH berpindah dari `22` ke `20022` dan hanya user pada `allowed_login_users` (`nafi`, dll.) yang dapat login SSH. Perbarui `ansible_port=20022` dan `ansible_user=nafi` di `inventory.ini` untuk eksekusi ulang berikutnya.
> 2. Bila saat eksekusi awal `22-firewall.yml` dijalankan sebelum SSH pindah dari port `22`, jalankan ulang `ansible-playbook playbooks/22-firewall.yml` (serta `playbooks/24-lock-unauthorized-users.yml` bila bootstrap awal menggunakan user non-root seperti `ubuntu`) dengan `ansible_port=20022` dan `ansible_user=nafi` untuk membersihkan sisa aturan port `22` dan mengunci akun bootstrap.

### Menjalankan Playbook Secara Mandiri atau Berdasarkan Tag
```bash
# Contoh menjalankan satu perintah modular secara terpisah
ansible-playbook playbooks/01-update-linux.yml --check
ansible-playbook playbooks/04-set-timezone.yml
ansible-playbook playbooks/06-set-hostname.yml
ansible-playbook playbooks/07-create-sudo-user.yml -e "primary_user_password=<PASSWORD_KUAT>"
ansible-playbook playbooks/08-install-monitoring-tools.yml
ansible-playbook playbooks/11-swapfile.yml
ansible-playbook playbooks/15-ulimit-nofile.yml

# Menjalankan per grup tag melalui site.yml
ansible-playbook site.yml --tags monitoring
ansible-playbook site.yml --tags node-exporter
ansible-playbook site.yml --tags security
ansible-playbook site.yml --skip-tags monitoring

# Contoh membuka port web & Grafana di firewall terpusat
ansible-playbook playbooks/22-firewall.yml -e "firewall_enable_web_ports=true firewall_open_grafana=true"
```

### Mengakses Prometheus & Grafana via SSH Port Forwarding
Karena default seluruh layanan observabilitas hanya *bind* ke `127.0.0.1`, gunakan SSH tunnel dari mesin lokal:

```bash
ssh -p 20022 -L 3000:127.0.0.1:3000 -L 9090:127.0.0.1:9090 -L 9443:127.0.0.1:9443 nafi@<SERVER_IP>
```

Setelah tunnel aktif, buka:
- **Grafana / Dokploy:** `http://127.0.0.1:3000`
- **Prometheus:** `http://127.0.0.1:9090`
- **Portainer CE (HTTPS):** `https://127.0.0.1:9443`

### Output & Self-Test Otomatis di Terminal
`ansible.cfg` mengaktifkan `stdout_callback = yaml`, `profile_tasks`, dan `timer`. Seluruh 25 playbook menjalankan **Self-Test (`assert` + `debug`)** di akhir eksekusi sehingga hasil verifikasi tampil terstruktur di terminal:
1. **`[UPDATE RESULT]`** — OS, kernel aktif, status update, dan status perlu reboot.
2. **`[EPEL REPORT]`** — Status repositori EPEL & CRB/PowerTools (RedHat).
3. **`[UNATTENDED-UPGRADES]`** — Status paket, timer systemd, atau cron update keamanan.
4. **`[TIMEZONE REPORT]`** — Zona waktu target, output `date +"%Z %z"`, dan symlink `/etc/localtime`.
5. **`[NTP REPORT]`** — Service `chrony`/`chronyd`, owner `/var/lib/chrony`, `chronyc tracking`, dan `chronyc sources`.
6. **`[HOSTNAME REPORT]`** — OS hostname aktif dan status guard `cloud-init`.
7. **`[USER SUDO REPORT]`** — Output `id <user>`, shell login, status SSH pubkey, dan verifikasi `sudo -l`.
8. **`[TOOLS REPORT]`** — Hasil verifikasi 7 tool CLI (`htop`, `ncdu`, `iotop`, `nethogs`, `sysstat`/`sar`, `btop`, `duf`) dan status kolektor `sysstat`.
9. **`[TCP BBR REPORT]`** — Dukungan kernel dan nilai `net.core.default_qdisc` / `net.ipv4.tcp_congestion_control`.
10. **`[SYSCTL REPORT]`** — Nilai aktif parameter hardening kernel & jaringan.
11. **`[SWAPFILE REPORT]`** — Tipe root filesystem, aksi swapfile, `/proc/swaps`, dan `free -h`.
12. **`[VM MEMORY REPORT]`** — Nilai aktif `vm.swappiness` dan `vm.vfs_cache_pressure`.
13. **`[JOURNALD REPORT]`** — Status `systemd-journald`, batas ukuran/retensi, dan `journalctl --disk-usage`.
14. **`[LOGROTATE REPORT]`** — Versi `logrotate`, kompresi, dry-run validation, dan scheduler aktif.
15. **`[ULIMIT REPORT]`** — Batas PAM `nofile`, `DefaultLimitNOFILE` systemd / `rc_ulimit` OpenRC, dan `fs.file-max`.
16. **`[QEMU-GA REPORT]`** — Virtualisasi, channel virtio-serial, versi `qemu-ga`, dan status service.
17. **`[NODE EXPORTER REPORT]`** — Versi, arsitektur, dan URL endpoint `/metrics`.
18. **`[PROMETHEUS REPORT]`** — Versi, URL listen, retensi TSDB, hasil `promtool check config`, dan jumlah target aktif.
19. **`[GRAFANA REPORT]`** — Nama service, versi, status database (`/api/health`), URL listen, lokasi `grafana.ini`, dan status datasource Prometheus.
20. **`[AUDITD REPORT]`** — Batas rotasi log, status service, jumlah rule CIS termuat (`auditctl -l`), dan status kernel audit (`auditctl -s`).
21. **`[MAC REPORT]`** — Engine MAC (`SELinux` / `AppArmor` / `LSM Check`), daftar kernel LSM aktif, dan status enforcement.
22. **`[FIREWALL REPORT]`** — Backend (`ufw`/`firewalld`/`nftables`), daftar port TCP/UDP terbuka, status port `22`, dan aturan aktif.
23. **`[FAIL2BAN REPORT]`** — `banaction` adaptif yang dipakai, port SSH terpantau, daftar jail aktif, dan status jail `sshd`.
24. **`[USER LOCK REPORT]`** — Daftar user ter-whitelist, user terkunci, dan peringatan guard bila sesi bootstrap aktif dilewati.
25. **`[SSH HARDENING REPORT]`** — Verifikasi konfigurasi efektif `sshd -T`, status port `20022` aktif, dan konfirmasi port `22` tertutup.

---

## Lisensi

Repositori ini dilisensikan di bawah **MIT License** — lihat file [LICENSE](LICENSE) untuk detail lengkap. Copyright (c) 2026 Faishal Nafi'.
