# 🚀 Kursus n8n: Dari Nol Sampai Jago (12 Minggu)

> Kurikulum belajar mandiri n8n dari pemula sampai siap jualan jasa automation.
> Estimasi waktu: **5–7 jam/minggu** (1 jam/hari + project weekend).

---

## 📋 Daftar Isi

- [Overview](#overview)
- [Prasyarat](#prasyarat)
- [Tools yang Dibutuhkan](#tools-yang-dibutuhkan)
- [Cara Pakai Kursus Ini](#cara-pakai-kursus-ini)
- [Bulan 1: Fondasi](#bulan-1-fondasi-week-14)
- [Bulan 2: Intermediate](#bulan-2-intermediate-week-58)
- [Bulan 3: Advanced & Monetization](#bulan-3-advanced--monetization-week-912)
- [Tracking Progress](#tracking-progress)
- [Sumber Belajar Pendukung](#sumber-belajar-pendukung)

---

## Overview

| Bulan | Fase | Goal |
|---|---|---|
| 1 | **Fondasi** | Paham konsep, bisa bikin workflow sederhana |
| 2 | **Intermediate** | Bisa integrasi banyak service + AI dasar |
| 3 | **Advanced** | Bisa bikin sistem produksi + monetisasi skill |

**Hasil akhir:** Punya 5+ workflow di portfolio + 1 capstone project + skill jualan jasa.

---

## Prasyarat

**Wajib:**
- Komputer/laptop (Windows/Mac/Linux)
- Internet stabil
- Akun email (untuk daftar layanan)
- Niat konsisten 5–7 jam/minggu

**Disarankan (bisa dipelajari sambil jalan):**
- Pemahaman dasar JSON
- Basic JavaScript (variable, function, array) — buat Week 4 ke atas
- Familiar dengan API concept

**TIDAK perlu:**
- Pengalaman coding berat
- Background IT formal

---

## Tools yang Dibutuhkan

### Gratis (siapkan dari Week 1):
- [ ] Akun [n8n Cloud](https://n8n.io) (free trial 14 hari) **ATAU** Docker untuk self-host
- [ ] Akun Gmail
- [ ] Akun Telegram + bikin bot via [@BotFather](https://t.me/botfather)
- [ ] Akun [GitHub](https://github.com)
- [ ] Editor teks: VS Code

### Berbayar (siapkan dari Week 7):
- [ ] OpenAI API key (top up $5 cukup buat belajar) **ATAU** Anthropic Claude API
- [ ] Akun Notion (gratis)
- [ ] Akun Airtable atau Google Sheets

### Optional (Week 10+):
- [ ] VPS murah (DigitalOcean/Hetzner ~$5/bulan) untuk self-hosting
- [ ] Domain (~$10/tahun) untuk webhook publik

---

## Cara Pakai Kursus Ini

1. **Ikutin urutan minggu** — jangan loncat, materi build up
2. **Setiap minggu** ada 4 bagian:
   - 📖 **Materi** — yang harus kamu pelajari
   - 🛠️ **Latihan** — exercise pendek (30–60 menit)
   - 🎯 **Project Mingguan** — applied project (2–3 jam)
   - ✅ **Checklist** — pastikan udah paham sebelum lanjut
3. **Dokumentasi:** Setiap project, screenshot workflow + tulis catatan singkat di folder `notes/`
4. **Commit ke GitHub** setiap selesai project — jadi portfolio kamu nanti
5. **Stuck?** Tanya di [n8n Community Forum](https://community.n8n.io) atau Discord

---

## Bulan 1: Fondasi (Week 1–4)

### 🟢 Week 1: Pengenalan & Setup

**📖 Materi (3 jam):**
- Apa itu workflow automation & kenapa penting
- Sejarah n8n: dari proyek personal ke startup $2.5B
- n8n vs alternatif (Zapier, Make.com, Power Automate)
- Lisensi "fair-code" — penting untuk komersial
- Cloud vs Self-host: kapan pilih yang mana
- Tour interface: Editor, Executions, Credentials, Settings

**🛠️ Latihan:**
1. Daftar n8n Cloud (atau install via Docker)
2. Eksplor semua menu, klik-klik tiap tab
3. Buka 1 template dari [n8n.io/workflows](https://n8n.io/workflows) dan baca alurnya

**🎯 Project Week 1: "Hello World" Workflow**
- Manual Trigger → Set Node (isi data nama) → Send to Telegram bot kamu
- **Output:** Pesan "Halo, [nama kamu]!" masuk ke Telegram

**✅ Checklist:**
- [ ] Bisa login & navigasi dashboard n8n
- [ ] Paham bedanya cloud vs self-host
- [ ] Berhasil eksekusi workflow pertama
- [ ] Telegram bot udah dapet pesan dari workflow

---

### 🟢 Week 2: Konsep Inti

**📖 Materi (4 jam):**
- Anatomi workflow: nodes, connections, executions
- **Trigger nodes**: Manual, Schedule, Webhook
- **Action nodes**: HTTP, Email, Database, dll
- Konsep **items** dan **data flow** (paling penting!)
- Struktur JSON dalam n8n
- Cara baca **expression** `{{ $json.fieldName }}`
- Pinning data buat testing

**🛠️ Latihan:**
1. Bikin workflow dengan 5 node berurutan
2. Modify data di tiap node pakai Set
3. Print struktur JSON pakai Edit Fields → tampilkan di console

**🎯 Project Week 2: "Daily Quote Sender"**
- Schedule Trigger (jam 8 pagi) → HTTP Request ke API quotes (`https://api.quotable.io/random`) → Format pakai Set node → Kirim ke Telegram
- **Output:** Tiap pagi dapet quote inspiratif di Telegram

**✅ Checklist:**
- [ ] Paham bedanya trigger vs action node
- [ ] Bisa baca struktur JSON output
- [ ] Bisa pakai expression `{{ $json.xxx }}`
- [ ] Schedule trigger berhasil jalan otomatis

---

### 🟢 Week 3: Workflow Sederhana

**📖 Materi (4 jam):**
- HTTP Request node mendalam (GET, POST, headers, query)
- Authentication: API key vs OAuth2 vs Basic Auth
- Email node (Gmail OAuth, SMTP)
- Telegram node lebih dalam (markdown, buttons)
- Slack/Discord webhook (tanpa OAuth)
- Cara debugging: liat eksekusi history

**🛠️ Latihan:**
1. Coba 3 public API berbeda (weather, currency, jokes)
2. Setup Gmail OAuth credential
3. Kirim email HTML formatted

**🎯 Project Week 3: "Daily Weather + News Digest"**
- Schedule (jam 7 pagi)
- → HTTP get weather (OpenWeatherMap API gratis)
- → HTTP get top 3 berita (NewsAPI gratis)
- → Format jadi pesan rapi (Set node + expressions)
- → Kirim via Email + Telegram

**✅ Checklist:**
- [ ] Bisa setup credential 2+ jenis (API key & OAuth)
- [ ] Bisa baca dokumentasi API dan implementasi di n8n
- [ ] Bisa format pesan HTML/markdown
- [ ] Workflow jalan tiap hari otomatis

---

### 🟢 Week 4: Manipulasi Data

**📖 Materi (5 jam):**
- **IF node** — conditional branching
- **Switch node** — multi-branch
- **Merge node** — gabung data dari banyak sumber
- **Filter node** — saring data
- **Set node** — transformasi field
- **Code node** intro — JavaScript basics
- Loop dasar: array operations
- Date & time manipulation di n8n

**🛠️ Latihan:**
1. Bikin workflow dengan branching IF (kondisi true/false)
2. Pakai Switch buat 4 cabang berbeda
3. Tulis 5 baris code di Code node

**🎯 Project Week 4: "Smart News Aggregator"**
- Get berita dari 3 source berbeda (HTTP)
- Filter: hanya kategori tertentu
- IF: kalau >5 berita → kirim sebagai digest, <5 → kirim per artikel
- Code node: deduplication berdasarkan judul
- Output ke Telegram dengan formatting kategori berbeda

**✅ Checklist:**
- [ ] Paham logika IF, Switch, Filter
- [ ] Bisa nulis JavaScript sederhana di Code node
- [ ] Bisa manipulasi array (filter, map, reduce dasar)
- [ ] Workflow handle case kosong (no data) tanpa error

**🏁 Akhir Bulan 1: Self-Assessment**
- [ ] Sudah punya 4 workflow jalan otomatis
- [ ] Paham 70%+ konsep dasar n8n
- [ ] Bisa bikin workflow simple tanpa nyontek
- [ ] Push semua project ke GitHub repo `n8n-learning`

---

## Bulan 2: Intermediate (Week 5–8)

### 🟡 Week 5: Integrasi Lanjut

**📖 Materi (5 jam):**
- HTTP Request advanced: pagination, retry, timeout
- **Webhook node** — terima data dari luar (webhooks)
- Database nodes: PostgreSQL, MySQL, MongoDB
- **Google Sheets** node mendalam (read, write, update, delete)
- **Notion** node (database operations)
- **Airtable** node
- File operations: Read/Write Binary File

**🛠️ Latihan:**
1. Setup webhook dan test pakai Postman/curl
2. CRUD operations di Google Sheets
3. Bikin database PostgreSQL gratis di [Supabase](https://supabase.com), connect ke n8n

**🎯 Project Week 5: "Lead Capture System"**
- Webhook trigger (terima form submission)
- Validasi data (Code node)
- Simpan ke Google Sheets
- Simpan ke Notion database
- Notif ke Telegram tim sales
- Auto-reply email ke leadnya

**Test:** Submit form pakai curl, lihat data muncul di 4 tempat

**✅ Checklist:**
- [ ] Bisa setup webhook dan terima POST request
- [ ] Bisa CRUD di Google Sheets / Notion
- [ ] Connect ke PostgreSQL eksternal
- [ ] Workflow handle data invalid dengan baik

---

### 🟡 Week 6: Logic Lanjut & Error Handling

**📖 Materi (5 jam):**
- **Split In Batches** node — handling data besar
- **Loop** patterns di n8n
- **Error Trigger** node — catch errors di workflow lain
- "Continue On Fail" setting per node
- "Retry on Fail" setting
- **Sub-workflows** (Execute Workflow node)
- Logging best practices
- Workflow naming convention

**🛠️ Latihan:**
1. Loop 100 item, kirim ke API dengan rate limit
2. Sengaja bikin error, tangani dengan Error Trigger
3. Pecah workflow besar jadi 3 sub-workflow

**🎯 Project Week 6: "Robust Daily Sync"**
- Sync 1000+ kontak dari Airtable ke CRM tiap pagi
- Pakai Split In Batches (50 per batch)
- Retry on fail 3x
- Error Trigger workflow: kalau ada error → log ke Sheets + alert Telegram
- Sub-workflow: validation logic terpisah

**✅ Checklist:**
- [ ] Workflow gak crash kalau 1 item error
- [ ] Bisa handle 1000+ items tanpa timeout
- [ ] Error tertangkap dan dilaporkan
- [ ] Workflow modular pakai sub-workflow

---

### 🟡 Week 7: AI Integration

**📖 Materi (6 jam):**
- LangChain dalam n8n — overview
- **OpenAI/Anthropic** node — chat completion
- **AI Transform** node — AI di tengah workflow
- Prompt engineering basics
- **Embeddings** dasar — apa & kenapa
- **Vector store** intro (Pinecone/Qdrant/Supabase)
- **Chat memory** — buffer & window memory
- Token usage & cost monitoring

**🛠️ Latihan:**
1. Bikin sentiment analyzer pakai OpenAI node
2. Eksperimen prompt: same input, beda prompt → beda output
3. Generate embedding dari text, store ke Supabase

**🎯 Project Week 7: "AI Customer Email Classifier"**
- Webhook receive email content
- AI Transform: klasifikasi (komplain/pertanyaan/pujian/spam)
- AI Transform: ekstrak entitas (nama, produk, urgency)
- Switch berdasarkan klasifikasi
- Auto-respond pakai AI dengan tone sesuai kategori
- Log semua di database

**✅ Checklist:**
- [ ] Paham cara kerja LLM nodes
- [ ] Bisa nulis prompt yang konsisten outputnya
- [ ] Paham trade-off cost vs quality
- [ ] Bisa parse output AI yang structured (JSON mode)

---

### 🟡 Week 8: Real-World Projects

**📖 Materi (3 jam):**
- Best practices: naming, folders, version control
- Workflow templates & reusability
- Documentation di dalam workflow (Sticky Notes)
- Sharing & exporting workflows
- Testing strategies

**🎯 Project Week 8: Pilih 2 dari 3 Project Besar**

**Option A: CRM Lead Automation**
- Form submission → enrich data via Clearbit API → score lead → assign ke sales → followup sequence

**Option B: Social Media Scheduler**
- Notion database → fetch scheduled posts → post ke Twitter/LinkedIn/Instagram di jam tertentu → log results back

**Option C: Customer Support Triage**
- Email/Slack masuk → AI classify priority → route ke channel tepat → SLA tracking → escalation jika overdue

**✅ Checklist:**
- [ ] Selesaikan 2 project besar end-to-end
- [ ] Tiap project ada README + screenshot
- [ ] Push ke GitHub portfolio
- [ ] Workflow modular & maintainable

**🏁 Akhir Bulan 2: Self-Assessment**
- [ ] Punya 8+ workflow di portfolio
- [ ] Bisa integrasi 5+ services berbeda
- [ ] Bisa pakai AI di workflow
- [ ] Bisa bayangin solusi automation untuk masalah orang lain

---

## Bulan 3: Advanced & Monetization (Week 9–12)

### 🔴 Week 9: AI Agents Mendalam

**📖 Materi (7 jam):**
- **AI Agent** node deep dive
- Tools/Functions calling
- Memory types: window, summary, vector
- Multi-step reasoning patterns
- ReAct pattern (Reason + Act)
- Agent debugging strategies
- Cost optimization untuk agents
- Kapan pakai Agent vs deterministic flow

**🛠️ Latihan:**
1. AI Agent dengan 3 tools sederhana
2. Tambahkan memory, test conversation continuity
3. Bandingin agent vs hardcoded flow untuk task yang sama

**🎯 Project Week 9: "Autonomous Research Agent"**
- User chat di Telegram → AI Agent
- Tools yang dimiliki agent:
  - Web search (SerpAPI / Brave Search)
  - Webpage scraper (HTTP + parser)
  - Calculator
  - Note saver (ke Notion)
- Agent harus bisa: research topic, summarize, save findings
- Bonus: tambah memory biar inget percakapan kemarin

**✅ Checklist:**
- [ ] Paham agentic loop di n8n
- [ ] Bisa kasih agent multiple tools
- [ ] Memory bekerja antar conversation
- [ ] Agent bisa nyelesaiin task multi-step tanpa intervention

---

### 🔴 Week 10: Production & Self-Hosting

**📖 Materi (6 jam):**
- Self-host n8n via Docker
- Docker Compose setup (n8n + Postgres + Redis)
- Environment variables & `.env` management
- Reverse proxy (Caddy/Nginx) + HTTPS
- Backup strategies (DB + workflows)
- **Queue mode** untuk skala besar
- Monitoring: logs, metrics, alerts
- Security hardening: webhook authentication, IP whitelist
- Update strategy & rollback

**🛠️ Latihan:**
1. Setup n8n self-host di VPS murah ($5/bulan)
2. Migrasi 1 workflow dari cloud ke self-host
3. Setup automated backup harian

**🎯 Project Week 10: "Production-Ready Setup"**
- VPS dengan Docker Compose
- HTTPS via Caddy + domain kamu
- Postgres persistent
- Backup ke S3/B2 daily
- Uptime monitor (UptimeRobot/Better Uptime)
- Document semua step di `DEPLOYMENT.md`

**✅ Checklist:**
- [ ] n8n jalan di VPS sendiri dengan HTTPS
- [ ] Backup otomatis & sudah test restore
- [ ] Paham trade-off self-host vs cloud
- [ ] Punya runbook untuk operational issues

---

### 🔴 Week 11: Advanced Patterns

**📖 Materi (6 jam):**
- Webhook patterns: idempotency, retry, dedup
- Rate limiting strategies (queue + delay)
- Caching dengan Redis
- Custom nodes (intro): kapan butuh & cara bikin
- Performance optimization
- Debugging executions yang complex
- Multi-tenant patterns (1 workflow handle banyak client)

**🛠️ Latihan:**
1. Bikin workflow yang handle 10K+ webhook/hari
2. Implement Redis cache untuk API yang lambat
3. Optimize 1 workflow lama: kurangi execution time 50%

**🎯 Project Week 11: "Scalable Webhook Handler"**
- Webhook terima data dari sistem eksternal
- Queue ke Redis (jangan langsung process)
- Worker workflow ambil dari queue, batch processing
- Dedup berdasarkan unique ID
- Rate limit ke API tujuan (max 10/sec)
- Dashboard di Google Sheets liat metrics real-time

**✅ Checklist:**
- [ ] Workflow bisa handle traffic burst tanpa drop
- [ ] Idempoten (data sama gak diproses 2x)
- [ ] Performance monitorable
- [ ] Pattern reusable untuk project lain

---

### 🔴 Week 12: Capstone & Monetization

**📖 Materi (3 jam):**
- Cara cari klien automation (LinkedIn, Upwork, lokal)
- Pricing models: per workflow, retainer, success-based
- Cara scoping & quoting project
- Kontrak & SLA basics
- Cara handover & maintain workflows untuk klien
- Marketing diri: portfolio, case study, testimonial

**🎯 Project Week 12: CAPSTONE — Pilih 1**

**Option A: "Mini Automation Agency Service"**
- Bikin landing page jasa kamu (carrd/framer)
- 3 paket service: Starter ($200), Pro ($500), Enterprise ($2000+)
- 5 case study dari project Week 1–11 (anonymize kalau perlu)
- Checklist intake klien
- Template kontrak

**Option B: "SaaS-style Internal Tool"**
- Build automation product untuk niche tertentu
- Contoh: "Auto-invoice generator untuk freelancer Indonesia"
- Tax-ready, kirim PDF, sync ke buku, reminder
- Multi-tenant: 1 deployment serve banyak user
- Pricing: $19/bulan per user

**Option C: "Open Source Contribution"**
- Bikin & publish 5 workflow templates ke n8n.io marketplace
- Bikin 1 custom node yang useful
- Tulis 3 tutorial blog/YouTube
- Build personal brand di n8n community

**✅ Checklist Akhir:**
- [ ] Capstone selesai & live
- [ ] Portfolio lengkap di GitHub + landing page
- [ ] Pricing & service offerings jelas
- [ ] Punya minimal 1 testimonial / 1 user / 1 klien
- [ ] Confident pitching automation services

---

## Tracking Progress

Pakai checklist ini buat track. Centang tiap selesai:

```
□ Week 1: Setup & Hello World
□ Week 2: Konsep inti
□ Week 3: Daily digest
□ Week 4: News aggregator
□ Week 5: Lead capture
□ Week 6: Robust sync
□ Week 7: AI classifier
□ Week 8: Real-world (2 of 3)
□ Week 9: Research agent
□ Week 10: Self-host production
□ Week 11: Scalable webhook
□ Week 12: Capstone
```

**Tips konsistensi:**
- Set jadwal fix (misal: Senin–Jumat 1 jam, Sabtu 3 jam project)
- Join komunitas (n8n Discord) buat akuntabilitas
- Share progress di Twitter/LinkedIn pakai hashtag #100DaysOfn8n
- Skip OK kalau sibuk, tapi jangan skip 2 minggu berturut-turut

---

## Sumber Belajar Pendukung

### 📚 Dokumentasi & Artikel Resmi
- [n8n Official Docs](https://docs.n8n.io)
- [n8n Workflow Templates](https://n8n.io/workflows)
- [n8n Blog](https://blog.n8n.io)

### 🎥 YouTube Channels (gratis)
- **n8n Official** — tutorial resmi
- **Maxime Topolov** — pattern advanced
- **Leon van Zyl** — automation business

### 💬 Komunitas
- [n8n Community Forum](https://community.n8n.io) — official, banyak Q&A
- n8n Discord — real-time help
- Subreddit `r/n8n`

### 🛠️ Tools Pendukung
- [Postman](https://postman.com) — test API
- [JSONLint](https://jsonlint.com) — validasi JSON
- [Regex101](https://regex101.com) — buat & test regex
- [Cron Expression Generator](https://crontab.guru) — buat schedule

### 📖 Bacaan Tambahan
- "API Design" oleh Arnaud Lauret
- "Designing Data-Intensive Applications" (advanced, tahun ke-2)
- Anthropic Prompt Engineering Guide

---

## ⚠️ Tips dari "Kakak Skeptis"

1. **Jangan skip latihan.** Baca materi tanpa praktek = sia-sia. n8n itu skill **kinestetik**, harus dicoba.
2. **Jangan loncat ke AI Agent dulu.** Banyak orang langsung Week 9, akhirnya bingung debugging karena fundamental kurang. Sabar.
3. **Cost LLM bisa mahal kalau gak hati-hati.** Set budget alert di OpenAI dashboard. $5–10 cukup untuk Bulan 2–3 kalau hemat.
4. **Self-host gak selalu lebih murah.** Hitung total cost (VPS + domain + waktu maintenance) sebelum mutusin.
5. **Hype 2026 banyak yang exaggerate.** "Earn $5K/month dengan automation" itu mungkin, tapi setelah skill matang & klien stabil — bukan dari Week 1.
6. **Update terus.** n8n rilis fitur baru tiap bulan. Subscribe newsletter mereka.

---

## 📈 Setelah 3 Bulan: Apa Selanjutnya?

Pilih jalur sesuai minat:

- **Freelance/Consultant** → Lanjut ke sales & marketing skill
- **Build Product** → Pelajari product management + UX
- **Engineer di Perusahaan** → Pelajari sistem terdistribusi, scale, security
- **Content Creator** → Bikin tutorial, build audience di niche n8n
- **Combine dengan AI Agent (OpenClaw, dll)** → Eksplorasi pattern hybrid

---

**Selamat belajar! Konsistensi > intensitas. 1 jam/hari selama 90 hari mengalahkan 8 jam sekali seminggu.** 🚀

---

*Kursus ini dibuat oleh Kiro AI sebagai panduan belajar mandiri. Sesuaikan dengan ritme kamu sendiri.*
*Last updated: May 2026*
