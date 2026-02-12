# PRD - WhatsApp AI Auto-Reply Bot

## 1. Ringkasan Produk

Bot WhatsApp yang secara otomatis membalas pesan masuk menggunakan AI (Large Language Model). Bot berjalan 24/7 dan mampu memahami konteks percakapan untuk memberikan respons yang natural dan relevan.

## 2. Masalah yang Diselesaikan

- Keterlambatan membalas pesan WhatsApp dari pelanggan/kontak
- Kebutuhan customer support otomatis di luar jam kerja
- Beban repetitif menjawab pertanyaan yang sama berulang kali

## 3. Target Pengguna

- Pemilik bisnis kecil-menengah yang menerima banyak pesan WhatsApp
- Individu yang ingin auto-reply cerdas (bukan sekadar template)

## 4. Fitur Utama

### 4.1 Auto-Reply dengan AI
- Menerima pesan masuk dari WhatsApp
- Memproses pesan menggunakan LLM (Claude / OpenAI)
- Mengirim balasan otomatis yang kontekstual

### 4.2 Manajemen Konteks Percakapan
- Menyimpan riwayat chat per kontak
- AI memahami konteks percakapan sebelumnya
- Batasan window konteks yang dapat dikonfigurasi

### 4.3 System Prompt yang Dapat Dikustomisasi
- Admin dapat mengatur persona/karakter bot
- Mendukung instruksi khusus (misal: info produk, FAQ, aturan bisnis)

### 4.4 Whitelist / Blacklist
- Pilih nomor mana yang dibalas otomatis
- Opsi: balas semua, hanya kontak tertentu, atau kecualikan kontak tertentu

### 4.5 Kontrol Manual Override
- Jika admin membalas manual, bot berhenti auto-reply untuk kontak tersebut selama periode tertentu
- Perintah khusus untuk mengaktifkan/menonaktifkan bot per chat

## 5. Fitur Opsional (Future)

- Dukungan pesan grup
- Kirim gambar/dokumen sebagai balasan
- Dashboard web untuk monitoring dan konfigurasi
- Analitik percakapan
- Multi-device / multi-nomor

## 6. Batasan & Constraint

- WhatsApp tidak menyediakan API resmi gratis untuk personal account; gunakan library unofficial (`whatsapp-web.js` / Baileys)
- Risiko akun di-ban jika terdeteksi bot oleh WhatsApp
- Rate limiting diperlukan untuk menghindari spam detection
- Biaya API AI per pesan (perlu perhitungan cost)

## 7. Metrik Keberhasilan

- Bot berhasil membalas >95% pesan masuk
- Rata-rata response time < 5 detik
- Uptime > 99%
- Tingkat kepuasan pengguna akhir (jika bisnis)

## 8. Tech Stack (Rekomendasi)

| Komponen        | Teknologi                     |
|-----------------|-------------------------------|
| Runtime         | Node.js (TypeScript)          |
| WA Client       | Baileys (ringan, aktif)       |
| AI Provider     | Anthropic Claude API          |
| Database        | SQLite (simple) / PostgreSQL  |
| Deployment      | VPS / Docker                  |
