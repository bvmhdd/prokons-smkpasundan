# Optimalisasi Infrastruktur Jaringan & Pengamanan Jalur Ujian TKA
## SMK Informatika Pasundan — Zero-Cost Architecture (Multi-Router Distribution)

[![MikroTik RouterOS](https://img.shields.io/badge/MikroTik-RouterOS_v7-00599C?logo=mikrotik&logoColor=white)](https://mikrotik.com)
[![GNS3 Network Simulator](https://img.shields.io/badge/GNS3-Local_Server-green?logo=gns3&logoColor=white)](https://gns3.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> **Proyek Konsultansi Jaringan — Semester 5 (Kelas 5A SISTEL)**  
> **Mitra Proyek:** SMK Informatika Pasundan  
> **Fokus Utama:** Pengamanan Jalur Ujian CBT TKA (84 PC), Penyelesaian Masalah Wi-Fi Ruang Guru, dan Pemecahan Beban Jaringan Tanpa Pengadaan Alat Baru (*Zero-Cost Optimization*).

---

## 📌 1. Latar Belakang & Permasalahan

Berdasarkan audit infrastruktur jaringan di SMK Informatika Pasundan:
1. **Beban Tinggi Jam Sibuk (08.00–13.00):** Wi-Fi Ruang Guru mengalami gejala *"Terkoneksi tanpa akses"*, *"Sering logout sendiri"*, dan *"Buffering"*.
2. **Keterbatasan Spesifikasi Router:** Router eksisting adalah **MikroTik hAP lite (RB941-2nD)** dengan CPU single-core 650 MHz dan RAM 32MB. Menangani 80+ PC ujian sekaligus bersamaan dengan Wi-Fi guru berisiko memicu CPU 100% dan *freeze*.
3. **Event Berisiko Tinggi (TKA / CBT):** Pelaksanaan ujian melibatkan **84 unit PC** secara simultan di 2 laboratorium (**Lab TJKT: 42 PC** dan **Lab MP: 40 PC**).
4. **Peluang Aset Idle:** Sekolah memiliki **20 unit router MikroTik hAP lite idle** yang belum dimanfaatkan di gudang.

---

## 💡 2. Solusi: Arsitektur Distribusi 5-Router Zero-Cost (Gambar 5 Laporan)

Daripada membeli router enterprise mahal, solusi terbaik adalah **memecah beban komputasi jaringan** menggunakan aset router idle yang sudah dimiliki sekolah:

<p align="center">
  <a href="assets/topologi_distribusi_zero_cost_hd.png">
    <img src="assets/topologi_distribusi_zero_cost_hd.png" alt="Gambar 5: Topologi Distribusi Zero Cost" width="100%"/>
  </a>
  <br>
  <em><b>Gambar 5:</b> Topologi Distribusi 5-Router Zero-Cost SMK Informatika Pasundan (Klik gambar untuk resolusi Ultra-HD • Format sumber: <a href="assets/topologi_distribusi_zero_cost.svg"><b>SVG</b></a> • <a href="assets/topologi_distribusi_zero_cost.drawio"><b>Draw.io</b></a>)</em>
</p>

<details>
<summary><b>📐 Lihat Diagram Alur Logis (Versi Teks / Mermaid)</b></summary>

```mermaid
%%{init: {
  'theme': 'neutral',
  'flowchart': {
    'curve': 'linear',
    'nodeSpacing': 28,
    'rankSpacing': 55
  }
}}%%

flowchart LR
    CLOUD(["<b>Internet ISP</b><br/>Fibernet 100 Mbps Dedicated"])
    MODEM["<b>Modem ISP (ONT)</b><br/>192.168.1.1 / IP Publik"]
    R1["<b>R1-CORE-ROUTER</b><br/>MikroTik hAP lite (NAT & QoS)<br/>WAN ether1: DHCP/Static ISP<br/>LAN ether2: 10.10.10.1/24<br/>MGMT ether3: 192.168.88.1/24"]
    CORE_SW["<b>GIGABIT CORE SWITCH</b><br/>TP-Link 16/24-Port<br/>Backbone: 10.10.10.0/24"]

    CLOUD -->|"Fiber Optic"| MODEM
    MODEM -->|"ether1 (WAN)"| R1
    R1 -->|"ether2 → Port 23"| CORE_SW

    subgraph ZTKA["ZONA PRIORITAS (VIP) — LAB UJIAN TKA / CBT (84 PC)"]
        direction LR
        R2["<b>R2-TKA-GATEWAY</b><br/>WAN: 10.10.10.2/24<br/>ether2 TJKT: 192.168.20.1/24<br/>ether3 MP: 192.168.21.1/24<br/>ether4 Proktor: 192.168.22.1/24"]
        SW_TKA["<b>Switch Gigabit Lab TKA</b><br/>Cascade 16-Port"]
        PC_TJKT["<b>42 PC Lab TJKT</b><br/>192.168.20.10–.60<br/>PCQ 2M/1M • Lease 3d"]
        PC_MP["<b>40 PC Lab MP</b><br/>192.168.21.10–.60<br/>PCQ 2M/1M • Lease 3d"]
        SRV_PRK["<b>Server Proktor</b><br/>192.168.22.10–.20<br/>Priority 1 • CIR 10M"]

        R2 -->|"Uplink LAN"| SW_TKA
        SW_TKA --> PC_TJKT
        SW_TKA --> PC_MP
        SW_TKA --> SRV_PRK
    end

    subgraph ZRG["ZONA RUANG GURU — DHCP Pool: 10.10.10.100–.200"]
        direction TB
        AP1["<b>AP Tenda 1</b><br/>10.10.10.11/24 • Ch. 1 (Bridge)"]
        AP2["<b>AP Tenda 2</b><br/>10.10.10.12/24 • Ch. 6 (Bridge)"]
        AP3["<b>AP Tenda 3</b><br/>10.10.10.13/24 • Ch. 11 (Bridge)"]
    end

    subgraph ZAS["ZONA ADMINISTRASI & SISWA — Subnet: 10.10.10.0/24"]
        direction TB
        AP_GR["<b>AP Ruang GR / TU</b><br/>10.10.10.14/24 • Kepsek/Admin"]
        AP_LT2["<b>AP Lantai 2</b><br/>10.10.10.15/24 • Selasar BYOD"]
    end

    subgraph ZBJ["ZONA BENGKEL JURUSAN — Pemisahan Beban Praktik"]
        direction LR
        R3["<b>R3-BENGKEL-TKJ</b><br/>WAN: 10.10.10.3/24<br/>LAN: 192.168.30.1/24<br/>Limit: 15M"]
        R4["<b>R4-BENGKEL-TBSM</b><br/>WAN: 10.10.10.4/24<br/>LAN: 192.168.40.1/24<br/>Limit: 10M"]
        R5["<b>R5-BENGKEL-MP</b><br/>WAN: 10.10.10.5/24<br/>LAN: 192.168.50.1/24<br/>Limit: 15M"]

        SW_TKJ["<b>Switch Lab TKJ</b><br/>192.168.30.10–.50"]
        SW_TBSM["<b>Switch Lab TBSM</b><br/>192.168.40.10–.50"]
        SW_MP["<b>Switch Lab MP</b><br/>192.168.50.10–.50"]

        R3 -->|"ether2"| SW_TKJ
        R4 -->|"ether2"| SW_TBSM
        R5 -->|"ether2"| SW_MP
    end

    CORE_SW ==>|"Kabel 9 VIP • CIR 75M (Prio 1)"| R2
    CORE_SW -->|"Kabel 1"| AP1
    CORE_SW -->|"Kabel 2"| AP2
    CORE_SW -->|"Kabel 3"| AP3
    CORE_SW -->|"Kabel 7"| AP_GR
    CORE_SW -->|"Kabel 8"| AP_LT2
    CORE_SW -->|"Kabel 4"| R3
    CORE_SW -->|"Kabel 5"| R4
    CORE_SW -->|"Kabel 6"| R5

    classDef core fill:#ffffff,stroke:#1e3a5f,stroke-width:2px,color:#0f172a
    classDef device fill:#f8fafc,stroke:#64748b,stroke-width:1.4px,color:#0f172a
    classDef vip fill:#ffffff,stroke:#991b1b,stroke-width:2px,color:#7f1d1d

    class CLOUD,MODEM,R1,CORE_SW core
    class R2,SRV_PRK vip
    class SW_TKA,PC_TJKT,PC_MP,AP1,AP2,AP3,AP_GR,AP_LT2,R3,R4,R5,SW_TKJ,SW_TBSM,SW_MP device

    style ZTKA fill:#ffffff,stroke:#b91c1c,stroke-width:1.5px,stroke-dasharray:6 4
    style ZRG  fill:#ffffff,stroke:#64748b,stroke-width:1.2px,stroke-dasharray:6 4
    style ZAS  fill:#ffffff,stroke:#64748b,stroke-width:1.2px,stroke-dasharray:6 4
    style ZBJ  fill:#ffffff,stroke:#64748b,stroke-width:1.2px,stroke-dasharray:6 4
```

</details>

---

## 📊 3. Master Rencana Pengalamatan IP (IP Addressing Plan)

| No | Perangkat / Segmen | Port / Interface | Alamat IP | Subnet | Gateway | Rentang DHCP Pool | Keterangan |
|:--:|:---|:---:|:---:|:---:|:---:|:---:|:---|
| **1** | **`R1-CORE-ROUTER`** | `ether1` | Sesuai ISP | - | Modem ISP | - | Uplink Utama Internet |
| | | `ether2` | **`10.10.10.1`** | `/24` | - | - | Backbone Distribusi Sekolah |
| | | `loopback` | **`8.8.8.8`** | `/32` | - | - | Simulator Internet (Simulasi) |
| **2** | **Ruang Guru (AP 1, 2, 3)** | LAN | `10.10.10.11 - .13` | `/24` | `10.10.10.1` | - | Bridge Mode (Kanal 1, 6, 11) |
| | **Client Ruang Guru** | WiFi | Dinamis | `/24` | `10.10.10.1` | **`.100 - .200`** | DHCP dari Core Router |
| **3** | **AP Kepsek & Selasar** | LAN | `10.10.10.14 - .15` | `/24` | `10.10.10.1` | - | Bridge Mode |
| **4** | **`R2-TKA-GATEWAY`** | `ether1` | **`10.10.10.2`** | `/24` | `10.10.10.1` | - | Uplink Kabel 9 VIP |
| | ↳ **Lab TJKT (42 PC)** | `ether2` | **`192.168.20.1`** | `/24` | `192.168.20.1` | **`.10 - .60`** | PCQ 2M/1M (Lease 3 Hari) |
| | ↳ **Lab MP (40 PC)** | `ether3` | **`192.168.21.1`** | `/24` | `192.168.21.1` | **`.10 - .60`** | PCQ 2M/1M (Lease 3 Hari) |
| | ↳ **Server Proktor** | `ether4` | **`192.168.22.1`** | `/24` | `192.168.22.1` | **`.10 - .20`** | Priority 1 (CIR 10 Mbps) |
| **5** | **`R3-BENGKEL-TKJ`** | `ether1` | **`10.10.10.3`** | `/24` | `10.10.10.1` | - | Uplink Kabel 4 |
| | ↳ **Praktik TKJ** | `ether2` | **`192.168.30.1`** | `/24` | `192.168.30.1` | **`.10 - .50`** | Limit Simple Queue 15M |
| **6** | **`R4-BENGKEL-TBSM`** | `ether1` | **`10.10.10.4`** | `/24` | `10.10.10.1` | - | Uplink Kabel 5 |
| | ↳ **Praktik TBSM** | `ether2` | **`192.168.40.1`** | `/24` | `192.168.40.1` | **`.10 - .50`** | Limit Simple Queue 10M |
| **7** | **`R5-BENGKEL-MP`** | `ether1` | **`10.10.10.5`** | `/24` | `10.10.10.1` | - | Uplink Kabel 6 |
| | ↳ **Praktik MP** | `ether2` | **`192.168.50.1`** | `/24` | `192.168.50.1` | **`.10 - .50`** | Limit Simple Queue 15M |

---

## 📁 4. Struktur Direktori Repositori

```text
├── Konfigurasi Router & Mikrotik/
│   ├── Simulasi GNS3/                    # Script siap pakai untuk simulasi GNS3 (CHR)
│   │   ├── 01-R1-CORE-ROUTER.rsc         # (Simulator 8.8.8.8, Backbone, Bandwidth Server)
│   │   ├── 02-R2-TKA-GATEWAY.rsc         # (PCQ 2M/1M, Queue Tree, Lab TJKT & MP)
│   │   ├── 03-R3-BENGKEL-TKJ.rsc         # (Subnet 192.168.30.0/24)
│   │   ├── 04-R4-BENGKEL-TBSM.rsc        # (Subnet 192.168.40.0/24)
│   │   ├── 05-R5-BENGKEL-MP.rsc          # (Subnet 192.168.50.0/24)
│   │   └── README-SIMULASI-GNS3.md       # Panduan pengujian GNS3 & VPCS
│   │
│   └── Implementasi Asli/                # Script untuk hardware fisik MikroTik hAP lite
│       ├── 01-R1-CORE-ROUTER.rsc         # (ISP Fibernet 100M, FastTrack bypass)
│       ├── 02-R2-TKA-GATEWAY.rsc         # (Lightweight Mangle hemat CPU 650 MHz)
│       ├── 03-R3-BENGKEL-TKJ.rsc         # (Subnet Praktik TKJ)
│       ├── 04-R4-BENGKEL-TBSM.rsc        # (Subnet Praktik TBSM)
│       ├── 05-R5-BENGKEL-MP.rsc          # (Subnet Praktik MP)
│       └── README-IMPLEMENTASI-ASLI.md   # SOP Reset & Wiring Fisik
│
├── Data Sekolah/                         # Foto survei lapangan & backup eksisting
├── Dokumen PDF/                          # Berkas PDF laporan resmi proyek konsultasi
├── assets/                               # Diagram arsitektur & fishbone SVG
│
├── Laporan Komprehensif Optimalisasi Jaringan SMK Informatika Pasundan.docx # Berkas Laporan Utama
├── Analisis dan Strategi Prioritas TKA.md
├── Brainstorming dan Analysis Plan.md
├── Panduan Simulasi GNS3 dan Implementasi MikroTik.md
├── Instrumen Pengumpulan Data.md
├── Spesifikasi Infrastruktur Sekolah.md
└── Objektif.md
```

---

## 🚀 5. Cara Penggunaan

### A. Untuk Simulasi di GNS3:
1. Buka project di **GNS3**, pastikan node router menggunakan template **MikroTik CHR**.
2. Buka terminal console masing-masing router.
3. Import atau copy-paste isi file dari folder `Konfigurasi Router & Mikrotik/Simulasi GNS3/`.
4. Uji koneksi internet simulator: `/ping 8.8.8.8` dari router mana pun.
5. Panduan lengkap pengujian ada di [README-SIMULASI-GNS3.md](Konfigurasi%20Router%20%26%20Mikrotik/Simulasi%20GNS3/README-SIMULASI-GNS3.md).

### B. Untuk Implementasi Hardware Asli:
1. Reset router hAP lite: **No Default Configuration** & **Do Not Backup**.
2. Login Winbox via MAC Address.
3. Paste script dari folder `Konfigurasi Router & Mikrotik/Implementasi Asli/`.
4. Panduan kabel dan SOP hari-H ujian tersedia di [README-IMPLEMENTASI-ASLI.md](Konfigurasi%20Router%20%26%20Mikrotik/Implementasi%20Asli/README-IMPLEMENTASI-ASLI.md).

---

## 👥 Tim Konsultan
* **Muhammad Muhibin** — Sistem Telekomunikasi (Kelas 5A SISTEL)
* **Mitra:** SMK Informatika Pasundan
