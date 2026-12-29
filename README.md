# Infra-Kit
Reusable Infrastructure as Code (IaC) templates, modular Ansible playbooks, container stacks, and server configuration blueprints.

---

## Ringkasan Struktur Repositori

```text
Infra-Kit/
├── AI-Infra/                         # Blueprint infrastruktur AI/LLM & inference stack
├── Ansible/                          # Playbook automasi server Linux modular (Stage 1 s.d. Stage 44)
│   ├── ansible.cfg                   # Konfigurasi global Ansible (inventory, YAML output, timer)
│   ├── inventory.ini.example         # Template daftar host, grup, & kredensial SSH
│   ├── group_vars/all.yml            # Pengaturan variabel default bersama
│   ├── wireguard-clients/            # Template & penyimpanan hasil konfigurasi WireGuard client
│   ├── site.yml                      # Master playbook (orkestrasi Stage 1–26 & Opt-in 27–44)
│   └── playbooks/                    # Playbook modular (1 playbook = 1 perintah)
├── Architecture/                     # Diagram topologi, ADR, & desain sistem
├── Databases/                        # Konfigurasi, tuning, & blueprint backup database
│   └── postgresql/                   # Blueprint PostgreSQL 17
├── Docker/                           # Stack container & template Docker Compose
├── Observability/                    # Konfigurasi monitoring, alerting, & telemetry
├── Scripts/                          # Utilitas shell script administrasi & recovery Linux
├── Terraform/                        # Modul & environment Terraform/OpenTofu (dev/staging/prod)
├── Tools/                            # Utilitas CLI & exporter infrastruktur
├── .gitignore                        # Pengecualian file lokal, rahasia, & state
├── LICENSE                           # Lisensi MIT
└── README.md                         # Ringkasan & panduan pemakaian repositori
```

---

## Dukungan Sistem Operasi (6 Family Linux)

Seluruh playbook mendukung init system **`systemd`** dan **`OpenRC`** lintas 6 family induk Linux:

| OS Family | Contoh Distribusi | Package Manager |
| :--- | :--- | :--- |
| **Debian** | Debian, Ubuntu, Linux Mint, Kali, Pop!_OS | `apt` |
| **RedHat** | RHEL, Rocky Linux, AlmaLinux, CentOS, Fedora, Oracle Linux | `dnf` / `dnf5` / `yum` |
| **Suse** | SLES, openSUSE Leap, openSUSE Tumbleweed | `zypper` |
| **Archlinux** | Arch Linux, Manjaro, EndeavourOS | `pacman` |
| **Alpine** | Alpine Linux | `apk` |
| **Gentoo** | Gentoo, Funtoo | `emerge` |

---

## Ringkasan Daftar Playbook Ansible

### A. Tahap Baseline, Observabilitas & Keamanan (`site.yml` default: Stage 1–26)

| Stage | Playbook | Ringkasan Fungsi | Tag |
| :---: | :--- | :--- | :--- |
| 1 | `playbooks/01-update-linux.yml` | Update & upgrade paket OS + cek kebutuhan reboot | `baseline`, `update` |
| 2 | `playbooks/02-epel-repo.yml` | Aktifkan repositori EPEL & CRB/PowerTools (RedHat non-Fedora) | `baseline`, `epel` |
| 3 | `playbooks/03-unattended-upgrades.yml` | Aktifkan pembaruan keamanan otomatis | `baseline`, `unattended-upgrades` |
| 4 | `playbooks/04-set-timezone.yml` | Atur zona waktu sistem ke WIB (`Asia/Jakarta`) | `baseline`, `timezone` |
| 5 | `playbooks/05-ntp-chrony.yml` | Sinkronisasi waktu NTP dengan Chrony | `baseline`, `ntp`, `chrony` |
| 6 | `playbooks/06-set-hostname.yml` | Atur hostname OS & `/etc/hosts` *(opsional di `site.yml`)* | `baseline`, `hostname` |
| 7 | `playbooks/07-create-sudo-user.yml` | Buat user admin (`nafi`) & hak `sudo`/`wheel` | `baseline`, `users`, `sudo` |
| 8 | `playbooks/08-add-ssh-key.yml` | Tambahkan & verifikasi SSH public key user *(opsional jika belum diisi di `site.yml`)* | `baseline`, `ssh-key` |
| 9 | `playbooks/09-install-monitoring-tools.yml` | Pasang 7 CLI tools (`htop`, `ncdu`, `iotop`, `nethogs`, `sysstat`, `btop`, `duf`) + aktifkan `sysstat` | `tools`, `sysstat` |
| 10 | `playbooks/10-kernel-bbr.yml` | Aktifkan modul kernel `tcp_bbr` & TCP BBR | `kernel`, `bbr` |
| 11 | `playbooks/11-kernel-sysctl-hardening.yml` | Hardening kernel & network stack (`sysctl`) | `kernel`, `sysctl`, `security` |
| 12 | `playbooks/12-swapfile.yml` | Buat & aktifkan emergency `/swapfile` (2 GB) | `storage`, `swap` |
| 13 | `playbooks/13-vm-memory-sysctl.yml` | Tuning VM memory (`vm.swappiness`, `vm.vfs_cache_pressure`) | `kernel`, `memory` |
| 14 | `playbooks/14-journald-limits.yml` | Batasi ukuran & retensi log `systemd-journald` | `logging`, `journald` |
| 15 | `playbooks/15-logrotate.yml` | Pasang & aktifkan `logrotate` beserta kompresi | `logging`, `logrotate` |
| 16 | `playbooks/16-ulimit-nofile.yml` | Atur batas open files (`nofile` 65535 & `fs.file-max`) | `kernel`, `ulimit` |
| 17 | `playbooks/17-qemu-guest-agent.yml` | Pasang & aktifkan QEMU Guest Agent (khusus VM KVM/QEMU) | `virtualization`, `qemu-guest-agent` |
| 18 | `playbooks/18-node-exporter.yml` | Pasang Prometheus Node Exporter di seluruh target host | `monitoring`, `node-exporter` |
| 19 | `playbooks/19-prometheus.yml` | Pasang Prometheus Server 3.x *(host `[monitoring]` / semua bila kosong)* | `monitoring`, `prometheus` |
| 20 | `playbooks/20-grafana.yml` | Pasang Grafana OSS + datasource Prometheus *(host `[monitoring]` / semua)* | `monitoring`, `grafana` |
| 21 | `playbooks/21-auditd.yml` | Pasang `auditd` dengan CIS audit rules & rotasi log 50 MB | `security`, `auditd` |
| 22 | `playbooks/22-mac-security.yml` | Tegakkan Mandatory Access Control (SELinux / AppArmor) | `security`, `mac` |
| 23 | `playbooks/23-firewall.yml` | Konfigurasi host firewall terpusat *default-deny* (`ufw`/`firewalld`/`nftables`) | `security`, `firewall` |
| 24 | `playbooks/24-fail2ban.yml` | Pasang & aktifkan proteksi brute-force Fail2ban | `security`, `fail2ban` |
| 25 | `playbooks/25-lock-unauthorized-users.yml` | Kunci `root` & user interaktif di luar whitelist | `security`, `lock-users` |
| 26 | `playbooks/26-ssh-hardening.yml` | Hardening CIS SSH & migrasi aman port `22` → `20022` | `security`, `ssh` |

### B. Modul Workload, Panel, VPN, IaC, Branding & Utilitas Opt-In (Tag `never`: Stage 27–44)

Hanya berjalan bila dipanggil langsung atau memakai `--tags`:

| Stage | Playbook | Ringkasan Fungsi | Tag |
| :---: | :--- | :--- | :--- |
| 27 | `playbooks/27-docker.yml` | Pasang Docker Engine, Compose v2, Buildx, & rotasi log | `never`, `docker` |
| 28 | `playbooks/28-docker-swarm.yml` | Inisialisasi & gabungkan cluster Docker Swarm | `never`, `docker-swarm` |
| 29 | `playbooks/29-portainer.yml` | Pasang Portainer CE (otomatis mode Standalone / Swarm) | `never`, `portainer` |
| 30 | `playbooks/30-nginx-proxy-manager.yml` | Pasang Nginx Proxy Manager (Docker Compose) | `never`, `nginx-proxy-manager` |
| 31 | `playbooks/31-dokploy.yml` | Pasang Dokploy PaaS (Debian/RedHat `x86_64`/`arm64`) | `never`, `dokploy` |
| 32 | `playbooks/32-aapanel.yml` | Pasang aaPanel unattended (VPS bersih, OS resmi) | `never`, `aapanel` |
| 33 | `playbooks/33-cyberpanel.yml` | Pasang CyberPanel OpenLiteSpeed unattended (VPS bersih, OS resmi) | `never`, `cyberpanel` |
| 34 | `playbooks/34-tailscale.yml` | Pasang Tailscale Mesh VPN (repo resmi, opsional auth key) | `never`, `tailscale` |
| 35 | `playbooks/35-wireguard-server.yml` | Pasang WireGuard VPN Server + NAT & simpan info endpoint | `never`, `wireguard-server` |
| 36 | `playbooks/36-wireguard-clients.yml` | Pasang WireGuard Clients, simpan `.conf` ke `wireguard-clients/`, & auto-connect | `never`, `wireguard-clients` |
| 37 | `playbooks/37-ansible.yml` | Pasang Ansible + Python3 (+ Git/sshpass) | `never`, `ansible` |
| 38 | `playbooks/38-terraform.yml` | Pasang HashiCorp Terraform CLI (repo resmi / binary terverifikasi SHA256) | `never`, `terraform` |
| 39 | `playbooks/39-motd-dashboard.yml` | Pasang Dynamic MOTD / System Dashboard kustom (`LintasAsia Group`) | `never`, `motd`, `branding` |
| 40 | `playbooks/40-login-banner.yml` | Pasang Pre-Login SSH (`/etc/issue.net`) & Console (`/etc/issue`) Banner (`LintasAsia Group`) | `never`, `login-banner`, `branding` |
| 41 | `playbooks/41-neofetch.yml` | Pasang `neofetch` atau fallback otomatis (`fastfetch` / `screenfetch` + CLI shim) | `never`, `neofetch` |
| 42 | `playbooks/42-gitlab-swarm.yml` | Deploy GitLab Server (`ce`/`ee`) sebagai stack Docker Swarm + `/dev/shm` tmpfs | `never`, `gitlab-swarm`, `gitlab` |
| 43 | `playbooks/43-gitlab-omnibus.yml` | Pasang & konfigurasi GitLab Omnibus (`ce`/`ee`) langsung di OS + `gitlab-sshd` | `never`, `gitlab-os`, `gitlab` |
| 44 | `playbooks/44-kubernetes.yml` | Pasang `containerd` + `kubeadm`/`kubelet`/`kubectl` & inisialisasi cluster (+ Flannel/Calico CNI) | `never`, `kubernetes`, `k8s` |

---

## Tata Cara Pemakaian

### 1. Prasyarat & Persiapan Inventory
- **Control node:** Ansible dan Python 3 terpasang.
- **Target host:** Akses SSH aktif, Python tersedia, serta user dengan hak `sudo`.

Masuk ke direktori `Ansible/`, salin template inventory, dan sesuaikan alamat IP, user SSH, serta grup opsional (`[monitoring]`, `[swarm_managers]`, `[swarm_workers]`, `[wireguard_server]`, `[wireguard_clients]`):

```bash
cd Ansible
cp inventory.ini.example inventory.ini
```

### 2. Pengaturan Variabel Utama (`Ansible/group_vars/all.yml`)
Nilai default aman sudah disiapkan di `Ansible/group_vars/all.yml` dan dapat diubah di file tersebut atau di-override saat runtime dengan `-e`:
- **Akun & SSH (`07`–`08` & `26`):** `primary_user` (`nafi`), `primary_user_password` (**wajib diisi saat eksekusi** via `-e` atau Ansible Vault), `primary_user_ssh_pubkey` / `ssh_public_key` / `ssh_public_keys`, `ssh_public_key_file` / `ssh_public_key_files`, `ssh_key_user` (default `primary_user`), `ssh_key_exclusive` (`false`), `allowed_login_users`, `ssh_target_port` (`20022`).
- **Hostname pada `site.yml`:** `site_manage_hostname: false` (ubah ke `true` jika ingin `site.yml` ikut menyamakan hostname VPS).
- **Mesh & VPN (`34`–`36`):** `tailscale_auth_key` (opsional, untuk join otomatis tanpa login interaktif), `wireguard_interface` (`wg0`), `wireguard_port` (`51820`), `wireguard_subnet` (`10.8.0.0/24`), `wireguard_client_allowed_ips`, `wireguard_client_dns`. Template dan hasil file `.conf` client tersimpan di `Ansible/wireguard-clients/` (lihat `Ansible/wireguard-clients/clients.yml.example`).
- **IaC Control Node (`37`–`38`):** `terraform_version` (`1.17.3`), `terraform_install_method` (`auto` | `binary`).
- **Dynamic MOTD & Pre-Login Banner (`39`–`40`):** `motd_brand_title` / `login_banner_brand` (`LintasAsia Group`), `motd_dashboard_subtitle` (`System Dashboard`), `motd_disable_default_scripts` (`true` — menonaktifkan & mem-backup MOTD lama/vendor di `/var/backups/infra-kit-motd/`), `motd_links`, `login_banner_docs_url`, `login_banner_support_url`, `login_banner_infra_url`.
- **System Info Fetcher (`41`):** `neofetch_install_method` (`auto` | `binary`), `neofetch_preferred_order` (`[neofetch, fastfetch, screenfetch]`), `neofetch_create_cli_shim` (`true`), `neofetch_fastfetch_fallback_version` (`2.73.1`).
- **GitLab Server (`42`–`43`):** `gitlab_edition` (`ce` | `ee`), `gitlab_image_tag` (`latest`), `gitlab_external_url`, `gitlab_http_port` (`8929` Swarm), `gitlab_omnibus_http_port` (`80` OS), `gitlab_ssh_port` (`2224` Git SSH), `gitlab_swarm_bind_host` (`127.0.0.1`), `gitlab_shm_size` (`2g`), `gitlab_initial_root_password` *(opsional via `-e`/Vault)*.
- **Kubernetes Cluster (`44`):** `kubernetes_minor_version` (`v1.32`), `kubernetes_pod_network_cidr` (`10.244.0.0/16`), `kubernetes_service_cidr` (`10.96.0.0/12`), `kubernetes_cni_plugin` (`flannel` | `calico` | `none`), `kubernetes_calico_version` (`v3.28.0`), `kubernetes_disable_swap` (`true`), `kubernetes_allow_control_plane_scheduling` (`true`). Guna multi-node, atur grup opsional `[k8s_masters]` & `[k8s_workers]` di `inventory.ini`.
- **Port Firewall Terpusat (`23-firewall.yml`):** secara default hanya membuka port SSH (`20022`). Aktifkan sesuai kebutuhan layanan:
  - `firewall_enable_web_ports: true` (port `80`, `443`)
  - `firewall_open_prometheus: true` (`9090`), `firewall_open_node_exporter: true` (`9100`), `firewall_open_grafana: true` (`3000`)
  - `firewall_open_docker_swarm: true` (`2377/tcp`, `7946/tcp+udp`, `4789/udp`)
  - `firewall_open_portainer: true` (`9443`), `firewall_open_npm_admin: true` (`81`), `firewall_open_dokploy: true` (`3000`), `firewall_open_aapanel: true` (`7800`), `firewall_open_cyberpanel: true` (`7080`, `8090`)
  - `firewall_open_tailscale: true` (`41641/udp`), `firewall_open_wireguard: true` (`51820/udp`)
  - `firewall_open_gitlab: true` (HTTP GitLab Swarm/OS & `443`), `firewall_open_gitlab_ssh: true` (`2224/tcp` Git SSH)
  - `firewall_open_kubernetes: true` (`6443`, `2379`–`2380`, `10250`, `10257`, `10259/tcp` & `8472/udp` Flannel) + `firewall_open_kubernetes_nodeport: true` (`30000`–`32767/tcp`)
  - `firewall_extra_tcp_ports` / `firewall_extra_udp_ports` untuk port kustom tambahan.

### 3. Menjalankan Seluruh Baseline Sekaligus (`site.yml`)

```bash
# Menggunakan extra-vars untuk password user utama
ansible-playbook site.yml -e "primary_user_password=<PASSWORD_KUAT>"

# Atau menggunakan Ansible Vault
ansible-playbook site.yml -e @secrets.yml --ask-vault-pass

# Contoh sekaligus membuka port web dan menyinkronkan hostname
ansible-playbook site.yml -e "primary_user_password=<PASSWORD_KUAT> firewall_enable_web_ports=true site_manage_hostname=true"
```

> **Catatan setelah Stage 26 selesai:**
> 1. Port SSH berubah dari `22` ke `20022` dan hanya user pada `allowed_login_users` (`nafi`, dll.) yang dapat login SSH. Perbarui `ansible_port=20022` dan `ansible_user=nafi` di `inventory.ini` untuk eksekusi berikutnya.
> 2. Bila `23-firewall.yml` dijalankan sebelum migrasi SSH, jalankan ulang `ansible-playbook playbooks/23-firewall.yml` (serta `playbooks/25-lock-unauthorized-users.yml` jika bootstrap awal memakai user non-root seperti `ubuntu`) setelah beralih ke `ansible_port=20022` dan `ansible_user=nafi` untuk membersihkan sisa aturan port `22` dan mengunci akun bootstrap.

### 4. Menjalankan Playbook Mandiri atau Berdasarkan Tag

```bash
# Dry-run & eksekusi 1 playbook spesifik
ansible-playbook playbooks/01-update-linux.yml --check
ansible-playbook playbooks/04-set-timezone.yml
ansible-playbook playbooks/06-set-hostname.yml
ansible-playbook playbooks/07-create-sudo-user.yml -e "primary_user_password=<PASSWORD_KUAT>"
ansible-playbook playbooks/08-add-ssh-key.yml -e "ssh_public_key_file=~/.ssh/id_ed25519.pub"
ansible-playbook playbooks/08-add-ssh-key.yml -e "ssh_key_user=nafi ssh_public_key='ssh-ed25519 AAAA...'"
ansible-playbook playbooks/09-install-monitoring-tools.yml
ansible-playbook playbooks/23-firewall.yml -e "firewall_enable_web_ports=true"

# Menjalankan kelompok modul melalui site.yml
ansible-playbook site.yml --tags monitoring
ansible-playbook site.yml --tags security
ansible-playbook site.yml --skip-tags monitoring

# Menjalankan modul opt-in (container, control panel, & VPN)
ansible-playbook playbooks/27-docker.yml
ansible-playbook playbooks/28-docker-swarm.yml
ansible-playbook playbooks/29-portainer.yml
ansible-playbook playbooks/30-nginx-proxy-manager.yml
ansible-playbook playbooks/31-dokploy.yml
ansible-playbook playbooks/32-aapanel.yml
ansible-playbook playbooks/33-cyberpanel.yml
ansible-playbook playbooks/34-tailscale.yml -e "tailscale_auth_key=<TS_AUTH_KEY>"
ansible-playbook playbooks/35-wireguard-server.yml -l wireguard_server
ansible-playbook playbooks/36-wireguard-clients.yml -l wireguard_clients
ansible-playbook playbooks/37-ansible.yml
ansible-playbook playbooks/38-terraform.yml
ansible-playbook playbooks/39-motd-dashboard.yml
ansible-playbook playbooks/40-login-banner.yml
ansible-playbook playbooks/41-neofetch.yml
ansible-playbook playbooks/42-gitlab-swarm.yml -e "gitlab_external_url=https://gitlab.example.com"
ansible-playbook playbooks/43-gitlab-omnibus.yml -e "gitlab_external_url=https://gitlab.example.com"
ansible-playbook playbooks/44-kubernetes.yml

# Atau panggil opt-in melalui site.yml
ansible-playbook site.yml --tags docker,docker-swarm,portainer
ansible-playbook site.yml --tags docker,nginx-proxy-manager
ansible-playbook site.yml --tags dokploy
ansible-playbook site.yml --tags aapanel
ansible-playbook site.yml --tags cyberpanel
ansible-playbook site.yml --tags tailscale
ansible-playbook site.yml --tags wireguard-server,wireguard-clients
ansible-playbook site.yml --tags ansible,terraform
ansible-playbook site.yml --tags branding
ansible-playbook site.yml --tags neofetch
ansible-playbook site.yml --tags gitlab-swarm
ansible-playbook site.yml --tags gitlab-os
ansible-playbook site.yml --tags kubernetes
```

### 5. Mengakses Layanan Web Internal (SSH Tunnel)
Secara default, UI observabilitas dan manajemen container hanya *bind* ke `127.0.0.1`. Buka tunnel SSH dari mesin lokal:

```bash
ssh -p 20022 -L 3000:127.0.0.1:3000 -L 8929:127.0.0.1:8929 -L 9090:127.0.0.1:9090 -L 9443:127.0.0.1:9443 -L 81:127.0.0.1:81 nafi@<SERVER_IP>
```

Akses melalui browser lokal:
- **Grafana / Dokploy:** `http://127.0.0.1:3000`
- **GitLab (Docker Swarm default):** `http://127.0.0.1:8929`
- **Prometheus:** `http://127.0.0.1:9090`
- **Portainer CE:** `https://127.0.0.1:9443`
- **Nginx Proxy Manager (Admin UI):** `http://127.0.0.1:81`

### 6. Validasi Sintaks & Pemantauan Hasil di Terminal
Sebelum menjalankan playbook ke server target, validasi sintaks terlebih dahulu dengan:

```bash
ansible-playbook site.yml --syntax-check
```

`ansible.cfg` mengaktifkan output YAML terstruktur beserta durasi tiap task (`profile_tasks`, `timer`). Setiap playbook mengakhiri eksekusi dengan *self-test* otomatis (`assert` + ringkasan `[<KOMPONEN> REPORT]`) untuk memastikan layanan dan konfigurasi benar-benar aktif.

---

## Lisensi

Repositori ini dilisensikan di bawah **MIT License** — lihat file [LICENSE](LICENSE) untuk detail lengkap. Copyright (c) 2026 Faishal Nafi'.
