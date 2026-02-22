# 📡 MONITORING DEVICE YURXZ v8.0

Script monitoring Roblox otomatis yang mengirim laporan ke Discord Webhook secara berkala.

---

## ✨ Fitur

- 📊 Laporan otomatis ke Discord Webhook (Ping, RAM, FPS, CPU)
- 👤 Nama akun tersembunyi dengan spoiler Discord
- 🖼️ Avatar Roblox otomatis di setiap laporan
- 💰 Tracking coin/currency otomatis (C$, Coins, Money, dll)
- ⭐ Tracking Level/Rank
- 📍 Posisi karakter real-time
- 😴 Deteksi AFK otomatis
- ⚠️ Alert disconnect otomatis
- 💾 Save webhook & Discord ID permanen (tidak hilang saat ganti server)
- 🎣 Deteksi status fishing (Fisch)
- ⏱️ Pilihan interval laporan (30s, 1m, 2m, 5m)

---

## 🚀 Cara Pakai

### 1. Execute Script
Paste di executor Roblox kamu:
```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/yurakuncoba-ship-it/MONITORING-DEVICE-YURXZ/main/MONITORING-DEVICE-YURXZ.lua"))()
```

### 2. Isi Webhook
- Masukkan **Discord Webhook URL** kamu
- Masukkan **Discord ID** kamu (opsional, untuk ping saat disconnect)
- Klik **Save** agar tersimpan permanen

### 3. Pilih Interval
Pilih seberapa sering laporan dikirim: `30s`, `1m`, `2m`, atau `5m`

### 4. Start
Klik tombol **▶ START** dan GUI akan otomatis menghilang

---

## 📋 Isi Laporan Discord

| Field | Keterangan |
|-------|-----------|
| 🎣 Status | Status aktivitas (Fishing, Jalan, AFK, dll) |
| 👤 Akun | Username Roblox (tersembunyi/spoiler) |
| 📊 Kondisi | Kondisi keseluruhan (Normal, Lag, dll) |
| 📶 Ping | Ping ke server (ms) |
| 🧠 RAM | Penggunaan RAM |
| 🖥️ FPS | Frame per second |
| 💻 CPU | Beban CPU |
| 👥 Player | Jumlah player di server |
| 📍 Posisi | Koordinat karakter |
| ⭐ Level | Level/Rank karakter |
| 💰 Coin | Jumlah currency saat ini |
| 📈 +Sesi | Coin yang didapat dalam sesi ini |
| ⚡ /Jam | Estimasi coin per jam |

---

## ⚙️ Executor yang Didukung

- Synapse X
- KRNL
- Fluxus
- Delta
- Arceus X
- Hydrogen
- Trigon
- Dan executor lainnya

---

## ⚠️ Catatan

- Pastikan **HTTP Request** diaktifkan di executor
- Webhook URL harus dari Discord (`discord.com/api/webhooks/...`)
- Jangan share Webhook URL kamu ke publik

---

*Made by YURXZ*

