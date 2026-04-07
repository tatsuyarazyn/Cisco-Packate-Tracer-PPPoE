# 🚀 PPPoE ISP Mini Project

## 📌 Overview
Project ini adalah implementasi **PPPoE (Point-to-Point Protocol over Ethernet)** dalam skenario jaringan yang lebih realistis, dengan struktur mendekati arsitektur ISP sederhana.

Mencakup:
- Core router
- PPPoE server
- Distribusi ke client (wired & wireless)

---

## 🏗️ Network Topology

![Topology](topology.png)

### Struktur:
- **Core Network (Hijau)**  
  Backbone utama yang menghubungkan server dan distribusi jaringan

- **PPPoE Server & Routing (Biru)**  
  Mengatur autentikasi user dan distribusi IP

- **Distribution Layer (Orange & Cyan)**  
  Switch yang mendistribusikan koneksi ke client

- **Client Layer (Kiri)**  
  End-user (PC, Laptop, Smartphone via Wireless Router)

---

## ⚙️ Features
- PPPoE Server untuk autentikasi client
- Multi-client access (wired & wireless)
- IP assignment otomatis
- NAT untuk akses internet

---

## 🧠 How It Works
1. Client (PC / HP / Laptop) connect ke jaringan (via kabel / WiFi)
2. Client melakukan dial PPPoE
3. Server memvalidasi username & password
4. Jika berhasil → client mendapat IP
5. Traffic diarahkan ke core → internet

---

## 🛠️ Technologies Used
- MikroTik / Cisco (PPPoE & Routing)
- Switch Layer 2
- Wireless Router (Access Layer)
- Basic Networking (Routing, NAT, IP Addressing)

---

## ⚡ Configuration Overview

### 1. Core Setup
- Routing antar network
- Koneksi ke server dan distribusi

### 2. PPPoE Server
- Bind ke interface distribusi
- Setup IP pool
- Setup PPP profile

### 3. User Authentication
username: user1
password: 12345

---

## 📊 Use Case
- Simulasi ISP skala kecil
- Lab pembelajaran PPPoE + routing
- Dasar implementasi RT/RW Net

---

## 🔐 Security Notes
- Hindari default credential
- Gunakan password unik per user
- Batasi akses interface PPPoE

---

## 🧑‍💻 Author
Arip Rahman  
Future Network Engineer | Offensive Security Path

---

## 📝 Notes
Topologi ini dirancang untuk mendekati implementasi nyata dengan pemisahan layer:
Core → Distribution → Client

Cocok sebagai fondasi sebelum masuk ke:
- VLAN
- Radius
- Network segmentation lebih kompleks
