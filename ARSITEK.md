# Arsitektur - WhatsApp AI Auto-Reply Bot

## 1. Arsitektur yang Direkomendasikan: Event-Driven Modular Monolith

```
┌─────────────────────────────────────────────────────┐
│                    WhatsApp Bot                      │
│                                                      │
│  ┌──────────┐   ┌──────────┐   ┌────────────────┐  │
│  │ WA Layer │──>│ Message  │──>│   AI Service   │  │
│  │ (Baileys)│   │ Router   │   │ (Claude API)   │  │
│  │          │<──│          │<──│                │  │
│  └──────────┘   └────┬─────┘   └───────┬────────┘  │
│                      │                  │            │
│                 ┌────▼──────────────────▼────────┐  │
│                 │     Conversation Store          │  │
│                 │     (SQLite / Memory)           │  │
│                 └────────────────────────────────┘  │
│                                                      │
│  ┌──────────────────────────────────────────────┐   │
│  │              Config Manager                   │   │
│  │  (system prompt, whitelist, settings)         │   │
│  └──────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

### Mengapa Arsitektur Ini?

- **Simple**: Satu proses, mudah di-deploy dan debug
- **Cukup untuk skala kecil-menengah**: Tidak perlu microservices untuk bot personal/bisnis kecil
- **Modular**: Setiap komponen terpisah, mudah diganti (misal: ganti AI provider)
- **Event-driven**: Baileys sudah event-based, cocok untuk real-time messaging

## 2. Komponen Utama

### 2.1 WA Layer (`src/wa/`)
Bertanggung jawab atas koneksi ke WhatsApp.

```
src/wa/
  client.ts       # Inisialisasi dan manajemen koneksi Baileys
  auth.ts         # Penyimpanan session/auth state
  handlers.ts     # Event handler: on message, on connection update
```

- Menggunakan **Baileys** (bukan whatsapp-web.js) karena:
  - Lebih ringan (tidak perlu browser/puppeteer)
  - Multi-device support native
  - Komunitas aktif, update rutin
  - Memory footprint rendah

### 2.2 Message Router (`src/router/`)
Menentukan apakah pesan perlu dibalas dan bagaimana.

```
src/router/
  index.ts        # Logika routing utama
  filter.ts       # Whitelist/blacklist, anti-spam, rate limiter
  cooldown.ts     # Manual override & cooldown tracker
```

Flow:
1. Pesan masuk → Cek apakah dari grup atau personal
2. Cek whitelist/blacklist
3. Cek rate limit (misal: max 1 reply per 3 detik per kontak)
4. Cek cooldown (jika admin baru reply manual, skip)
5. Jika lolos semua filter → kirim ke AI Service

### 2.3 AI Service (`src/ai/`)
Interface ke LLM provider.

```
src/ai/
  index.ts        # Abstraksi AI provider
  claude.ts       # Implementasi Anthropic Claude
  prompt.ts       # System prompt builder
```

- Menggunakan **Anthropic Claude API** sebagai provider utama karena:
  - Respons natural dan kontekstual
  - Harga kompetitif
  - Context window besar (cocok untuk riwayat chat panjang)
- Abstraksi provider agar mudah switch ke OpenAI jika perlu

### 2.4 Conversation Store (`src/store/`)
Menyimpan riwayat percakapan per kontak.

```
src/store/
  index.ts        # Interface store
  sqlite.ts       # Implementasi SQLite
  schema.sql      # Skema database
```

**Skema database:**

```sql
CREATE TABLE conversations (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  contact_jid TEXT NOT NULL,
  role TEXT NOT NULL,          -- 'user' atau 'assistant'
  content TEXT NOT NULL,
  timestamp INTEGER NOT NULL
);

CREATE INDEX idx_contact ON conversations(contact_jid);
```

- **SQLite** dipilih karena:
  - Zero config, satu file
  - Cukup untuk ribuan percakapan
  - Tidak perlu server database terpisah
  - Mudah backup (copy file)

### 2.5 Config Manager (`src/config/`)

```
src/config/
  index.ts        # Load dan validasi config
  defaults.ts     # Default values
```

**File config (`config.json`):**

```json
{
  "ai": {
    "provider": "claude",
    "model": "claude-sonnet-4-5-20250929",
    "maxTokens": 500,
    "systemPrompt": "Kamu adalah asisten customer service yang ramah..."
  },
  "wa": {
    "replyToGroups": false,
    "whitelist": [],
    "blacklist": [],
    "rateLimitSeconds": 3,
    "manualOverrideCooldownMinutes": 30
  },
  "store": {
    "maxHistoryPerContact": 20
  }
}
```

## 3. Alur Data (Message Flow)

```
Pesan Masuk (WhatsApp)
       │
       ▼
  [WA Layer] ── deserialize message
       │
       ▼
  [Message Router]
       │── Grup? ──> Abaikan (default)
       │── Blacklist? ──> Abaikan
       │── Rate limited? ──> Abaikan
       │── Cooldown aktif? ──> Abaikan
       │
       ▼ (lolos semua filter)
  [Conversation Store] ── simpan pesan masuk
       │                ── ambil riwayat chat
       │
       ▼
  [AI Service]
       │── Bangun prompt (system + history + pesan baru)
       │── Kirim ke Claude API
       │── Terima respons
       │
       ▼
  [Conversation Store] ── simpan respons AI
       │
       ▼
  [WA Layer] ── kirim balasan ke WhatsApp
```

## 4. Struktur Project

```
wa_bot/
├── src/
│   ├── index.ts          # Entry point
│   ├── wa/
│   │   ├── client.ts
│   │   ├── auth.ts
│   │   └── handlers.ts
│   ├── router/
│   │   ├── index.ts
│   │   ├── filter.ts
│   │   └── cooldown.ts
│   ├── ai/
│   │   ├── index.ts
│   │   ├── claude.ts
│   │   └── prompt.ts
│   ├── store/
│   │   ├── index.ts
│   │   └── sqlite.ts
│   └── config/
│       ├── index.ts
│       └── defaults.ts
├── config.json
├── package.json
├── tsconfig.json
└── .env                  # ANTHROPIC_API_KEY
```

## 5. Dependensi Utama

```json
{
  "dependencies": {
    "@whiskeysockets/baileys": "^6.x",
    "@anthropic-ai/sdk": "^0.x",
    "better-sqlite3": "^11.x",
    "pino": "^9.x"
  },
  "devDependencies": {
    "typescript": "^5.x",
    "@types/better-sqlite3": "^7.x",
    "tsx": "^4.x"
  }
}
```

## 6. Deployment

**Rekomendasi: Docker di VPS**

```dockerfile
FROM node:20-slim
WORKDIR /app
COPY package*.json ./
RUN npm ci --production
COPY dist/ ./dist/
COPY config.json ./
CMD ["node", "dist/index.js"]
```

- VPS murah (2 vCPU, 1GB RAM sudah cukup)
- Gunakan `pm2` atau Docker untuk auto-restart
- Backup SQLite database secara berkala

## 7. Keamanan

- API key disimpan di `.env`, tidak di-commit ke git
- Rate limiting untuk mencegah spam
- Tidak menyimpan media/attachment (hanya teks)
- Session WhatsApp disimpan terenkripsi oleh Baileys

## 8. Alternatif Arsitektur (Tidak Direkomendasikan untuk Skala Ini)

| Arsitektur | Kelebihan | Mengapa Tidak Dipilih |
|---|---|---|
| Microservices | Skalabel | Overkill untuk bot personal, kompleksitas tinggi |
| Serverless (Lambda) | Auto-scale | WhatsApp butuh koneksi WebSocket persisten, tidak cocok |
| whatsapp-web.js | Populer | Butuh Chromium, berat, ~300MB RAM vs ~50MB Baileys |
