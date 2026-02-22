# 📡 MONITORING DEVICE YURXZ v8.0

> Script monitoring Roblox berbasis Discord Webhook — pantau karakter kamu secara real-time langsung ke Discord!

---

## ✨ Fitur Utama

- **📊 Laporan otomatis ke Discord** — kirim embed kaya informasi secara berkala ke webhook Discord
- **💰 Coin Tracker** — deteksi otomatis nilai koin/uang dari leaderstats (Coins, Money, Cash, Gold, C$, Shells, dll)
- **⚡ Coin Rate / Jam** — hitung estimasi pendapatan koin per jam selama sesi
- **🐟 Status Fisch** — deteksi aktivitas memancing (Casting, Reeling, Menunggu, Fishing)
- **😴 AFK Detection** — deteksi otomatis jika karakter tidak bergerak lebih dari 60 detik
- **📶 Monitor Performa** — ping, FPS, CPU load, dan penggunaan memory
- **🔴 Disconnect Alert** — kirim notifikasi & mention Discord ID saat koneksi terputus
- **💾 Simpan Konfigurasi** — webhook URL & Discord ID tersimpan otomatis (via file + getgenv)
- **🖥️ GUI Compact** — antarmuka kecil, bisa di-drag, auto-fade setelah start
- **🔒 Anti-Duplicate** — otomatis hentikan instance lama sebelum jalankan yang baru

---

## 📋 Informasi yang Dikirim ke Discord

Setiap laporan berisi:

| Kategori | Info |
|----------|------|
| 🎯 Status | Status Fisch, Nama akun, Status keseluruhan |
| 📈 Performa | Ping (ms), Memory (MB/GB), FPS |
| 🗺️ Game | Jumlah player, Posisi karakter, Level/Rank |
| 💰 Coin | Coin saat ini, +Coin sesi, Estimasi coin/jam |
| 🕐 Meta | Nomor laporan, Interval, Waktu |

---

## ⚙️ Konfigurasi

Edit bagian `CONFIG` di awal script:

```lua
local CONFIG = {
    WEBHOOK_URL = "https://discord.com/api/webhooks/GANTI_INI",
    DISCORD_ID  = "GANTI_USER_ID_DISCORD",
    AVATAR_URL  = "https://files.catbox.moe/wz24ac.png",
    INTERVAL    = 60,  -- detik antar laporan
}
```

| Parameter | Keterangan |
|-----------|------------|
| `WEBHOOK_URL` | URL Discord Webhook tempat laporan dikirim |
| `DISCORD_ID` | User ID Discord kamu (untuk di-mention saat disconnect) |
| `AVATAR_URL` | URL gambar avatar bot Discord |
| `INTERVAL` | Jeda antar laporan dalam detik |

> **Catatan:** Webhook URL dan Discord ID juga bisa diisi langsung di GUI tanpa edit script, dan akan tersimpan otomatis.

---

## 🚀 Cara Pakai

### Via Loadstring (GitHub Raw)
```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/YURXZandyow/MONITORING-DEVICE-YURXZ/main/MONITORING_DEVICE_YURXZ.lua"))()
```

### Via Paste Langsung
Salin seluruh isi script dan paste ke executor, lalu execute.

---

## 🎮 Cara Menggunakan GUI

1. **Isi Webhook URL** — paste Discord Webhook URL di kolom pertama
2. **Isi Discord ID** — (opsional) untuk mention saat disconnect
3. **Pilih Interval** — pilih 30s, 1 mnt, 2 mnt, atau 5 mnt
4. **Klik START MONITORING** — laporan langsung dikirim ke Discord
5. Klik **STOP** kapan saja untuk menghentikan

> GUI akan otomatis menyembunyikan diri setelah monitoring dimulai.

---

## 🛠️ Executor yang Didukung

| Executor | Status |
|----------|--------|
| Synapse X | ✅ |
| KRNL | ✅ |
| Fluxus | ✅ |
| Delta | ✅ |
| Arceus X | ✅ |
| Hydrogen | ✅ |
| Trigon | ✅ |
| Lainnya | ⚠️ Mungkin support (tergantung fitur HTTP) |

> **Penting:** Executor harus mendukung HTTP Request untuk mengirim laporan ke Discord Webhook.

---

## 📌 Command Tambahan

Hentikan monitoring dari console/script lain:
```lua
getgenv().MD_Stop()
```

---

## 🎮 Game yang Cocok

Script ini dioptimalkan untuk **Fisch** (game memancing Roblox), namun bisa digunakan di game Roblox apapun yang memiliki `leaderstats`.

---

## ⚠️ Catatan Penting

- Pastikan Discord Webhook URL valid sebelum memulai
- Memory warning aktif di **2500 MB**, critical di **4000 MB**
- AFK terdeteksi setelah karakter tidak bergerak selama **60 detik**
- Disconnect alert dikirim setelah ping timeout selama **30 detik**

---

## 👤 Credits

Dibuat oleh **YURXZ** — v8.0 Compact Edition
