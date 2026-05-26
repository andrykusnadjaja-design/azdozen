# 🟢 Week 1: Pengenalan & Setup (Detailed Guide)

> **Total waktu: 5–7 jam** (bisa dipecah jadi 5 sesi @ ~1 jam atau 1 weekend marathon)
>
> **Tujuan akhir:** Kamu punya akun n8n aktif + Telegram bot kamu sendiri + 1 workflow "Hello World" yang berhasil kirim pesan ke Telegram.

---

## 📋 Daftar Isi

- [Persiapan Sebelum Mulai](#persiapan-sebelum-mulai)
- [Sesi 1: Pengenalan (60 menit)](#sesi-1-pengenalan-60-menit)
- [Sesi 2: Sign Up n8n Cloud (45 menit)](#sesi-2-sign-up-n8n-cloud-45-menit)
- [Sesi 3: Setup Telegram Bot (45 menit)](#sesi-3-setup-telegram-bot-45-menit)
- [Sesi 4: Tour Interface n8n (60 menit)](#sesi-4-tour-interface-n8n-60-menit)
- [Sesi 5: Build Hello World Workflow (90 menit)](#sesi-5-build-hello-world-workflow-90-menit)
- [Sesi 6: Eksperimen & Dokumentasi (60 menit)](#sesi-6-eksperimen--dokumentasi-60-menit)
- [Common Errors & Solutions](#-common-errors--solutions)
- [Self-Check Questions](#-self-check-questions)
- [Bonus Exercises](#-bonus-exercises-optional)

---

## Persiapan Sebelum Mulai

**Yang perlu disiapkan:**
- [ ] Laptop/PC dengan Chrome/Firefox terbaru
- [ ] HP dengan aplikasi Telegram terinstall
- [ ] Email aktif (yang bisa kamu akses)
- [ ] Notepad/notes app untuk catatan
- [ ] Niat fokus 1–2 jam tanpa gangguan

**Mindset:**
- 💡 Gak harus paham 100% di Week 1 — ini fondasi
- 💡 Kalau stuck, **baca error message-nya** sebelum panik
- 💡 Tutorial ini step-by-step — ikutin urut, jangan loncat

---

## Sesi 1: Pengenalan (60 menit)

### 1.1 Apa itu Workflow Automation? (10 menit)

**Workflow automation** = otomatisasi tugas berulang lewat alur (workflow) yang dijalankan komputer, bukan kamu manual.

**Contoh tugas yang cocok diotomasi:**
- Setiap pagi cek cuaca + kirim ke grup keluarga
- Setiap email masuk dari klien penting → notif WA
- Setiap form website diisi → simpan ke spreadsheet + kirim email balasan
- Setiap jam 9 pagi → backup database

**Yang TIDAK cocok diotomasi (sekarang):**
- Tugas yang butuh judgment kompleks tiap kasus
- Tugas yang sekali jalan (one-off)
- Tugas yang udah lebih cepat manual

**Kenapa belajar n8n?**
- ✅ **Open source** (gratis, bisa self-host)
- ✅ **Visual** — drag & drop, gak harus jago coding
- ✅ **Powerful** — 400+ integrasi siap pakai
- ✅ **Aktif berkembang** — komunitas besar, fitur AI cepat ditambah
- ✅ **Komersial OK** — boleh dipakai jualan jasa

### 1.2 n8n vs Tools Lain (15 menit)

| Tool | Tipe | Harga | Keunggulan | Kelemahan |
|---|---|---|---|---|
| **n8n** | Open-source | Free (self-host) atau $20+/bulan cloud | Bisa self-host, fleksibel, banyak integrasi | Kurva belajar lebih curam |
| **Zapier** | SaaS | $20+/bulan | Paling user-friendly, banyak integrasi | Mahal di skala, terkunci di cloud |
| **Make.com** (Integromat) | SaaS | $9+/bulan | Visual lebih bagus, lebih murah dari Zapier | Logic kompleks lebih ribet |
| **Power Automate** | Microsoft | Bundled M365 | Kalau kamu udah pakai M365 | Locked-in ke ekosistem MS |
| **Pipedream** | SaaS | Free tier ok | Code-first, developer friendly | Less visual |

**TL;DR:** Belajar n8n = invest jangka panjang, transferable skill, bisa jualan jasa. Zapier/Make = lebih mudah dipakai user akhir tapi mahal di skala.

### 1.3 Cloud vs Self-host: Pilih Mana? (15 menit)

**n8n Cloud** (yang kita pakai di Week 1):
- ✅ Setup 5 menit, langsung jalan
- ✅ Auto-update, backup otomatis
- ✅ Cocok untuk **belajar**
- ❌ Berbayar setelah 14 hari ($20/bulan untuk starter)
- ❌ Data di server n8n

**Self-host** (kita bahas di Week 10):
- ✅ Gratis (cuma bayar VPS ~$5/bulan)
- ✅ Data di server kamu sendiri
- ✅ Full control
- ❌ Setup lebih ribet
- ❌ Harus maintain sendiri

**Untuk Week 1 → 9: pakai n8n Cloud** (free trial 14 hari cukup buat eksplor banyak hal)

### 1.4 Lisensi "Fair-Code" (10 menit)

**Penting kalau mau jualan jasa pakai n8n!**

n8n bukan murni open source. Pakai lisensi **"fair-code"** (Sustainable Use License). Singkatnya:
- ✅ **Boleh** pakai untuk diri sendiri
- ✅ **Boleh** pakai untuk klien (jualan jasa setup)
- ✅ **Boleh** modifikasi & self-host
- ❌ **Tidak boleh** jual n8n sebagai produk SaaS (host n8n untuk pengguna lain & charge mereka)
- ❌ **Tidak boleh** rebrand jadi produk kamu

**Bahasa awam:** Kamu jadi "konsultan/freelancer" pakai n8n = OK. Kamu bikin "ZapierClone.com pakai n8n" = TIDAK OK.

### 1.5 Catat di Notes (10 menit)

Buka notepad/Notion/file `notes/week-01.md` di repo kamu, tulis:
- Apa itu workflow automation (1 kalimat versi kamu)
- Kenapa kamu pilih belajar n8n
- 3 ide automation yang pengen kamu bikin (gak harus realistis)

---

## Sesi 2: Sign Up n8n Cloud (45 menit)

### 2.1 Daftar Akun (10 menit)

1. Buka https://n8n.io
2. Klik tombol **"Get Started"** atau **"Try for free"** (di pojok kanan atas)
3. Pilih **"Start free trial"** untuk n8n Cloud (bukan self-host dulu)
4. Daftar pakai email aktif kamu
5. Verifikasi email — buka inbox, klik link verifikasi
6. Pilih nama instance kamu (misal: `belajar-andry.app.n8n.cloud`)
   - ⚠️ **Nama ini permanent**, pilih yang serius
   - ⚠️ Pilih yang lowercase, no spaces, no special chars

### 2.2 First Login & Setup Wizard (15 menit)

Setelah login pertama, n8n nanya beberapa hal:

**Pertanyaan onboarding (jawab sesuai kondisi):**
- Role: pilih yang paling dekat (misal: "Developer" atau "Other")
- Use case: "Personal projects" oke
- Experience: "Beginner" oke

**Setup admin user:**
- Email: pakai email yang sama
- Password: **bikin yang kuat** (min 8 char, kombinasi)
- ⚠️ **Simpan password ini di password manager** (Bitwarden gratis & bagus)

### 2.3 Tour Pertama (20 menit)

Setelah masuk dashboard, kamu akan lihat layout seperti ini:

```
┌─────────────────────────────────────────────────────────┐
│  [n8n logo]  Workflows  Credentials  Executions  ⚙️  👤 │
├─────────────────────────────────────────────────────────┤
│                                                         │
│   📁 My workflows                                       │
│      [+ Add workflow]                                   │
│                                                         │
│      (kosong, belum ada workflow)                       │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**Klik-klik dulu menu ini, gak usah ngerti detail dulu:**

1. **Workflows** — daftar semua workflow kamu (sekarang masih kosong)
2. **Credentials** — tempat simpen API keys, OAuth tokens, password (encrypted)
3. **Executions** — log riwayat eksekusi workflow (sukses/gagal)
4. **Settings** (gear ⚙️) — pengaturan akun, billing, dll
5. **Templates** — workflow contoh dari komunitas (klik 1–2 buat liat)

**Latihan kecil:**
- [ ] Buka 1 template, baca alurnya (gak usah dipakai)
- [ ] Cek menu Credentials (masih kosong)
- [ ] Cek Executions (masih kosong)

---

## Sesi 3: Setup Telegram Bot (45 menit)

Telegram bot = bot otomatis di Telegram yang bisa dikontrol via API. Kita pakai sebagai "tujuan" workflow Hello World.

### 3.1 Bikin Bot via @BotFather (15 menit)

**BotFather** = bot resmi Telegram untuk bikin bot lain.

**Step-by-step:**

1. Buka aplikasi Telegram (HP atau desktop)
2. Search: **@BotFather** (yang verified, ada centang biru)
3. Klik **Start** (atau ketik `/start`)
4. Kirim perintah: `/newbot`
5. BotFather nanya **nama bot** — kasih nama bebas (misal: "Andry Belajar Bot")
6. BotFather nanya **username bot** — harus unik, harus berakhiran `bot`
   - Contoh valid: `andrybelajar_bot`, `andrylearningbot`
   - Contoh invalid: `andrybelajar`, `andry bot`
7. **PENTING:** BotFather kasih **token** kayak gini:
   ```
   1234567890:ABCdefGHIjklMNOpqrsTUVwxyz1234567890
   ```
8. **COPY token ini ke notepad SEMENTARA** — kita butuh nanti

⚠️ **JANGAN share token ini ke siapa-siapa**. Token = password bot kamu. Kalau bocor, orang bisa ambil alih.

### 3.2 Test Bot (10 menit)

1. Di hasil chat dengan BotFather, ada link bot kamu (format: `t.me/usernamebot`)
2. Klik link itu → buka chat dengan bot kamu
3. Klik **Start**
4. Bot belum bisa bales (karena belum dikonfigurasi)

**Bot kamu sekarang aktif tapi diem aja. Itu wajar.**

### 3.3 Dapatkan Chat ID Kamu (15 menit)

Untuk kirim pesan ke kamu, n8n butuh tau **Chat ID** kamu.

**Cara dapetin Chat ID:**

1. Di Telegram, search: **@userinfobot** (atau **@RawDataBot**)
2. Klik Start
3. Bot akan reply dengan info kamu, termasuk **ID** (angka, contoh: `123456789`)
4. **Copy ID ini ke notepad** — di sebelah token bot

**Format catatan kamu:**
```
=== n8n Telegram Setup ===
Bot Token: 1234567890:ABCdefGHIjklMNO...
Chat ID:   123456789
Bot URL:   t.me/andrybelajar_bot
```

### 3.4 Penting: Kirim Pesan Pertama ke Bot Kamu (5 menit)

⚠️ **Step yang sering kelewatan!**

Bot Telegram **hanya bisa kirim pesan ke user yang udah pernah chat dia duluan.**

**Lakukan ini:**
1. Buka chat dengan **bot kamu sendiri** (bukan BotFather)
2. Ketik dan kirim pesan apa aja: `halo`
3. Bot gak bales (wajar), tapi sekarang dia "boleh" kirim pesan ke kamu

Ini namanya **bot policy Telegram** — security feature biar bot gak spam orang random.

---

## Sesi 4: Tour Interface n8n (60 menit)

Sekarang masuk ke interface workflow editor.

### 4.1 Bikin Workflow Baru (5 menit)

1. Di dashboard n8n, klik **"+ Add workflow"** atau **"Create workflow"**
2. Kamu masuk ke **Workflow Editor** — kanvas kosong dengan 1 node "When clicking 'Test workflow'"
3. **Rename workflow:** klik nama default di kiri atas → ganti jadi `week-01-hello-world`
4. **Save** dengan tekan `Ctrl+S` (atau `Cmd+S` di Mac)

### 4.2 Anatomy Workflow Editor (20 menit)

Layout editor:

```
┌─────────────────────────────────────────────────────────────┐
│ [← Back] week-01-hello-world  [Test] [Save] [Activate ⚪]   │ ← Top bar
├──────────┬──────────────────────────────────────────────────┤
│          │                                                  │
│  Nodes   │                                                  │
│  Panel   │              KANVAS (Canvas)                     │
│  (kanan) │                                                  │
│          │       [Trigger node]                             │
│          │                                                  │
│          │                                                  │
├──────────┴──────────────────────────────────────────────────┤
│  Bottom panel: Executions log                                │
└──────────────────────────────────────────────────────────────┘
```

**Komponen penting:**

1. **Top bar:**
   - Nama workflow (clickable, bisa rename)
   - **Test workflow** — eksekusi sekali manual untuk test
   - **Save** — simpan perubahan (jangan lupa!)
   - **Activate** toggle — aktifkan workflow (jalan otomatis sesuai trigger)

2. **Kanvas (Canvas):**
   - Tempat node-node berada
   - Drag & drop untuk reposisi
   - Scroll untuk zoom (atau pakai tombol zoom)

3. **Nodes panel** (klik tombol "+" di kanan node):
   - Cari node berdasarkan nama
   - Klik untuk add ke kanvas

4. **Bottom panel:**
   - Liat execution log setelah test
   - Liat data yang lewat tiap node

### 4.3 Konsep Trigger vs Action (15 menit)

Setiap workflow punya 2 jenis node:

**🟦 Trigger Node** (node pertama, hanya 1 per workflow):
- Yang **memulai** workflow
- Contoh:
  - **Manual Trigger** — start manual klik tombol
  - **Schedule Trigger** — start sesuai jadwal (cron)
  - **Webhook Trigger** — start saat ada HTTP request masuk
  - **Telegram Trigger** — start saat ada pesan masuk ke bot

**🟥 Action Node** (bisa banyak):
- Yang **mengerjakan** sesuatu
- Contoh:
  - **HTTP Request** — call API
  - **Telegram** — kirim pesan
  - **Set** — set/transform data
  - **IF** — conditional logic

**Aturan dasar:**
```
[Trigger] → [Action 1] → [Action 2] → [Action 3]
```
Data ngalir dari kiri ke kanan. Tiap node terima data dari node sebelumnya, proses, lewatkan ke node berikutnya.

### 4.4 Konsep Items & Data Flow (20 menit)

**Konsep paling penting di n8n. PAHAMI INI.**

Data di n8n ngalir dalam bentuk **array of items** (kayak array JSON).

**Contoh:**
```json
[
  { "name": "Andry", "age": 25 },
  { "name": "Budi", "age": 30 }
]
```

Ini = **2 items**. Tiap node akan **eksekusi 2 kali** (sekali per item).

**Implikasinya:**
- Kalau trigger hasilkan 5 items → action node jalan 5x
- Tiap "execution per item" punya konteks data sendiri

**Cara akses data:**
- Pakai **expression** dengan format `{{ $json.fieldName }}`
- Contoh: `{{ $json.name }}` → akan jadi "Andry" untuk item 1, "Budi" untuk item 2

**Tester konsep ini:**
- Klik node Manual Trigger di workflow kamu
- Liat panel kanan: ada "Output Data"
- Output default 1 item kosong: `[{}]`

Jangan stress kalau bingung — kita praktekkan langsung di Sesi 5.

---

## Sesi 5: Build Hello World Workflow (90 menit)

Sekarang bagian seru: **bikin workflow pertama yang beneran jalan!**

### 5.1 Diagram Workflow (5 menit)

Tujuan: workflow yang kalau dieksekusi, kirim pesan "Halo, [Nama]!" ke Telegram kamu.

```
┌──────────────┐     ┌──────────┐     ┌──────────────┐
│   Manual     │ ──► │   Set    │ ──► │   Telegram   │
│   Trigger    │     │  Fields  │     │  Send Message│
└──────────────┘     └──────────┘     └──────────────┘
   Click test          Set name           Kirim ke Chat ID
```

### 5.2 Step 1: Tambah Manual Trigger (5 menit)

✅ Workflow baru kamu udah punya **Manual Trigger** by default. Skip ke Step 2.

Kalau gak ada:
1. Klik tombol "+" di kanvas
2. Search: "Manual"
3. Pilih **"On clicking 'Test workflow'"**

### 5.3 Step 2: Tambah Set Node (15 menit)

Set node = buat ngeset / transform data.

1. Klik tombol **"+"** di kanan Manual Trigger
2. Di search bar, ketik: **"Edit Fields"** (alias Set node)
3. Klik **"Edit Fields (Set)"**
4. Panel kanan kebuka — konfigurasi node

**Konfigurasi Set node:**

- **Mode:** Manual Mapping (default)
- Klik **"Add Field"**
  - Name: `name`
  - Type: String
  - Value: `Andry` (ganti dengan nama kamu)
- Klik **"Add Field"** lagi
  - Name: `message`
  - Type: String
  - Value: `Halo, ini pesan pertama dari workflow n8n saya! 🎉`

5. Klik **"Test step"** di pojok kanan atas panel
6. Liat output di panel bawah:
   ```json
   [
     {
       "name": "Andry",
       "message": "Halo, ini pesan pertama dari workflow n8n saya! 🎉"
     }
   ]
   ```

✅ Kalau output kayak gitu, lanjut. Kalau error, cek bagian [Common Errors](#-common-errors--solutions).

7. Tutup panel (klik X atau klik kanvas di luar panel)
8. **Save workflow** (`Ctrl+S`)

### 5.4 Step 3: Tambah Telegram Node (30 menit)

1. Klik **"+"** di kanan Set node
2. Search: **"Telegram"**
3. Pilih **"Telegram"** (bukan Telegram Trigger)
4. Pilih action: **"Send a text message"** (kalau muncul pilihan)

**Konfigurasi credential dulu:**

5. Di field **Credential to connect with**, klik **"Create new credential"**
6. Modal kebuka, isi:
   - **Access Token:** paste **bot token** dari BotFather (tadi disimpen di notepad)
7. Klik **"Save"**
8. n8n akan test koneksi — kalau hijau ✅ artinya berhasil

**Konfigurasi node:**

9. **Resource:** Message
10. **Operation:** Send a text message
11. **Chat ID:** paste **Chat ID kamu** (angka dari @userinfobot)
12. **Text:** klik field, lalu klik tombol **"Expressions"** (bukan Fixed)
    - Ketik: `{{ $json.message }}`
    - Atau drag dari panel kanan: ada list "Input Data" → drag field `message`
    
    Hasilnya kayak gini:
    ```
    {{ $json.message }}
    ```
    Dan preview akan show: `Halo, ini pesan pertama dari workflow n8n saya! 🎉`

**Test step:**

13. Klik **"Test step"**
14. **Cek Telegram kamu** — pesannya harus muncul!

✅ Berhasil? **SELAMAT!** 🎉 Kamu baru aja bikin workflow pertama!

❌ Gagal? Cek [Common Errors](#-common-errors--solutions).

### 5.5 Step 4: Test Full Workflow (5 menit)

1. Klik **"Test workflow"** di top bar (bukan "Test step")
2. Workflow akan eksekusi dari awal sampai akhir
3. Cek Telegram lagi — pesan baru muncul
4. Cek **Executions** tab di sidebar — ada log eksekusi sukses

### 5.6 Step 5: Tambah Sentuhan Personal (15 menit)

Modifikasi pesan biar lebih dinamis. Edit Set node:

**Field `message`:**
```
Halo {{ $json.name }}! 👋

Ini pesan pertama dari workflow n8n saya.

Tanggal: {{ $now.format('DD MMMM YYYY HH:mm') }}

Selamat belajar! 🚀
```

**Penjelasan:**
- `{{ $json.name }}` — ambil nama yang udah diset
- `{{ $now.format('...') }}` — ambil waktu sekarang dengan format custom
- `$now` adalah **built-in helper** di n8n (luxon)

Test ulang — sekarang pesan kamu lebih kece dengan timestamp.

### 5.7 Step 6: Save & Beri Catatan (15 menit)

1. **Save** workflow (`Ctrl+S`)
2. Klik kanan di kanvas → **"Add sticky note"**
3. Drag note dekat workflow, isi:
   ```
   📝 Hello World - Week 1
   
   Workflow ini kirim pesan "Halo" ke Telegram saya
   sebagai latihan pertama belajar n8n.
   
   Dibuat: [tanggal hari ini]
   ```
4. Save lagi

Sticky note = catatan visual di workflow. Berguna banget buat workflow kompleks nanti.

---

## Sesi 6: Eksperimen & Dokumentasi (60 menit)

### 6.1 Eksperimen: Modifikasi Workflow (30 menit)

Coba 3 modifikasi ini biar lebih paham:

**Eksperimen A: Multiple Items (10 menit)**

Edit Set node, ubah jadi mode **Manual Mapping**, dan di field `name` pakai expression yang return array. Atau, lebih gampang:

1. Hapus Set node
2. Tambah node **"Code"**
3. Kode JavaScript:
   ```javascript
   return [
     { json: { name: "Andry", message: "Halo Andry!" } },
     { json: { name: "Budi",  message: "Halo Budi!" } },
     { json: { name: "Cici",  message: "Halo Cici!" } }
   ];
   ```
4. Test workflow → **3 pesan masuk ke Telegram** karena 3 items

**Insight:** Tiap item = 1 eksekusi node berikutnya.

**Eksperimen B: Tambah Emoji Random (10 menit)**

Di Code node, tambah:
```javascript
const emojis = ["🎉", "🚀", "🌟", "🔥", "💪", "✨"];
const random = emojis[Math.floor(Math.random() * emojis.length)];

return [
  { json: { 
      name: "Andry", 
      message: `Halo Andry! ${random}` 
    }
  }
];
```

Test → tiap eksekusi emoji-nya beda.

**Eksperimen C: Chained Set Nodes (10 menit)**

Balikin ke Set node biasa. Tambah Set node KEDUA setelah Set pertama, isi:
- `greeting`: `Selamat pagi, {{ $json.name }}!`

Lihat di Telegram node — pakai `{{ $json.greeting }}` instead of `{{ $json.message }}`.

**Insight:** Data **terus dibawa** dari node ke node. Kamu bisa enrich data sambil lewat.

### 6.2 Dokumentasi (20 menit)

Buka file `notes/week-01.md` di repo kamu (atau bikin baru), tulis:

```markdown
# Week 1: Pengenalan & Setup

## 🎯 Yang Dipelajari
- Apa itu workflow automation
- Setup n8n Cloud + Telegram bot
- Konsep trigger vs action node
- Konsep items & data flow
- Cara pakai expression `{{ $json.xxx }}`

## 💡 Insight Penting
- Data di n8n = array of items
- Tiap item = 1 eksekusi node berikutnya
- Bot Telegram harus dichat duluan sebelum dia bisa kirim pesan
- Save sering pakai Ctrl+S — n8n gak auto-save

## ❓ Yang Masih Bingung
- [tulis di sini kalau ada]

## 🛠️ Project Mingguan: Hello World
- Status: ✅ Selesai
- Screenshot: (lampirin nanti)
- Kendala: [tulis kalau ada]

## 🔗 Resource Berguna
- n8n Docs: https://docs.n8n.io
- BotFather: https://t.me/botfather
- Userinfobot: https://t.me/userinfobot
```

### 6.3 Export Workflow & Push ke GitHub (10 menit)

1. Di n8n, klik **menu workflow** (3 titik di top bar)
2. Pilih **"Download"**
3. File `.json` ke-download
4. **PENTING:** Buka file `.json` di text editor, **HAPUS field `credentials.id`** (nilai unique kamu)
   - Atau cari pattern: `"credentials": { ... "id": "abc123..." }` → ganti `id` jadi string kosong
5. Save di folder `projects/week-01-hello-world/workflow.json` di repo kamu
6. Commit & push

⚠️ **Best practice:** Selalu strip credentials sebelum push ke public repo. Jangan sampai bot token kamu bocor di GitHub.

---

## ❌ Common Errors & Solutions

### Error 1: "Bad Request: chat not found"
**Penyebab:** Chat ID salah ATAU kamu belum chat bot duluan.

**Fix:**
1. Verify Chat ID dari @userinfobot
2. Buka chat bot kamu, kirim pesan apa aja (mis: `/start`)
3. Test workflow lagi

### Error 2: "Unauthorized" / "401"
**Penyebab:** Bot token salah.

**Fix:**
1. Buka @BotFather → `/mybots` → pilih bot kamu → "API Token"
2. Copy ulang token
3. Update credential di n8n

### Error 3: "Could not get parameter chatId"
**Penyebab:** Chat ID kosong atau format salah (harus angka, bukan string).

**Fix:**
1. Pastikan Chat ID = angka (mis: `123456789`)
2. Hapus quote/spasi di field

### Error 4: Set node test step gak ngeluarin data
**Penyebab:** Lupa run trigger dulu (n8n butuh "input" untuk Set node).

**Fix:**
1. Klik node Manual Trigger → "Execute step"
2. Baru klik Set node → "Test step"

### Error 5: Expression `{{ $json.name }}` gak resolve
**Penyebab:** Lupa toggle dari "Fixed" ke "Expression" di field tersebut.

**Fix:**
1. Klik field
2. Toggle ke **"Expression"** (ada icon `{}`)
3. Baru ketik expression-nya

### Error 6: "Cannot read properties of undefined"
**Penyebab:** Mau akses field yang gak ada di data.

**Fix:**
1. Test step node sebelumnya, liat output
2. Pastikan field name sama persis (case-sensitive!)
3. Pakai optional chaining kalau perlu: `{{ $json?.name }}`

### Error 7: Telegram pesan masuk tapi format aneh
**Penyebab:** Karakter `<`, `>`, `&` di-parse sebagai HTML.

**Fix:**
1. Di Telegram node, set **Parse Mode** = "None" atau "Markdown"
2. Atau escape karakter: `&lt;`, `&gt;`, `&amp;`

### Error 8: "Workflow execution failed"
**Penyebab:** Error di salah satu node.

**Fix:**
1. Buka tab **Executions** di sidebar
2. Klik execution yang failed
3. Lihat node mana yang merah, baca error message-nya
4. Fix sesuai error

---

## ✅ Self-Check Questions

Pastikan kamu bisa jawab ini sebelum lanjut ke Week 2:

1. **Apa beda trigger node dan action node?**
   <details><summary>Jawaban</summary>
   Trigger memulai workflow (cuma 1 di awal). Action mengerjakan tugas (bisa banyak).
   </details>

2. **Kalau trigger ngeluarin 5 items, berapa kali action node setelahnya jalan?**
   <details><summary>Jawaban</summary>
   5 kali — sekali per item.
   </details>

3. **Cara ambil nilai field "email" dari data sebelumnya pakai expression?**
   <details><summary>Jawaban</summary>
   `{{ $json.email }}`
   </details>

4. **Kenapa bot Telegram harus dichat duluan sebelum dia bisa kirim pesan?**
   <details><summary>Jawaban</summary>
   Security feature Telegram — biar bot gak bisa spam orang random.
   </details>

5. **Apa fungsi Sticky Note di n8n?**
   <details><summary>Jawaban</summary>
   Catatan visual di kanvas untuk dokumentasi workflow. Tidak mempengaruhi eksekusi.
   </details>

6. **Apa beda "Test step" dan "Test workflow"?**
   <details><summary>Jawaban</summary>
   Test step = eksekusi 1 node aja (pakai data dari step sebelumnya yang udah dieksekusi). Test workflow = eksekusi seluruh workflow dari awal.
   </details>

7. **Apa lisensi n8n? Boleh dipakai untuk klien?**
   <details><summary>Jawaban</summary>
   Fair-code (Sustainable Use License). Boleh untuk klien (jasa setup), tidak boleh dijadikan produk SaaS.
   </details>

**Score:**
- 7/7 → Mantap, lanjut Week 2!
- 5–6/7 → Review yang salah, baru lanjut
- <5/7 → Ulangi sesi yang relevan, jangan buru-buru

---

## 🎁 Bonus Exercises (Optional)

Kalau Week 1 selesai cepat dan masih semangat, coba ini:

### Bonus 1: Schedule Trigger
Ganti Manual Trigger jadi **Schedule Trigger** (jalan tiap menit) → workflow auto-spam Telegram kamu.
**(Inget matikan setelah test, biar gak kebanjiran notif)** 😅

### Bonus 2: Multiple Recipients
Modifikasi Code node return 3 items dengan Chat ID berbeda. Telegram node akan kirim ke 3 orang berbeda.
*(Butuh Chat ID teman kamu)*

### Bonus 3: Conditional Greeting
Pakai `$now.hour` di expression. Kalau jam < 12 → "Selamat pagi", < 17 → "Selamat siang", else "Selamat malam".

```javascript
{{ $now.hour < 12 ? 'Selamat pagi' : $now.hour < 17 ? 'Selamat siang' : 'Selamat malam' }}
```

### Bonus 4: Format Markdown
Set Telegram **Parse Mode** = Markdown. Pakai:
- `*bold*`
- `_italic_`
- `` `code` ``
- `[link](https://google.com)`

### Bonus 5: Random Quote
Tambah HTTP Request node sebelum Set:
- URL: `https://api.quotable.io/random`
- Method: GET

Pakai output-nya: `{{ $json.content }}` — quote akan random tiap eksekusi.
*(Bocoran Week 2 nih)* 😉

---

## 🏁 Akhir Week 1: Final Checklist

Sebelum lanjut ke Week 2, pastikan semua ini ✅:

- [ ] n8n Cloud account aktif
- [ ] Telegram bot dibuat & token disimpan aman
- [ ] Chat ID kamu udah dapet
- [ ] Workflow `week-01-hello-world` berhasil kirim pesan ke Telegram
- [ ] `Test workflow` (full run) sukses
- [ ] Sudah eksperimen modifikasi workflow (minimal 1)
- [ ] Catatan Week 1 di `notes/week-01.md`
- [ ] Workflow di-export & push ke GitHub (`projects/week-01-hello-world/`)
- [ ] Update `PROGRESS.md` di repo

**Selamat! Kamu udah lewatin minggu paling penting — minggu setup. 90% dropout terjadi di sini, dan kamu udah survive. 🎉**

**Next: [Week 2 — Konsep Inti](../README.md#-week-2-konsep-inti)** (data flow, JSON, expressions lebih dalam)

---

## 📌 Quick Reference

**Shortcuts n8n:**
- `Ctrl+S` / `Cmd+S` — Save workflow
- `Ctrl+Enter` / `Cmd+Enter` — Test workflow
- `Tab` — Buka node panel (dengan node aktif)
- `Spacebar + drag` — Pan canvas
- `Ctrl+scroll` — Zoom in/out

**Useful Telegram bots:**
- `@BotFather` — Bikin & manage bot
- `@userinfobot` — Dapat Chat ID kamu
- `@RawDataBot` — Dapat Chat ID + info lengkap

**Useful n8n expressions:**
```
{{ $json.fieldName }}        → akses field input
{{ $now }}                   → timestamp sekarang
{{ $now.format('DD/MM/YY') }}→ format tanggal custom
{{ $today }}                 → tanggal hari ini (00:00)
{{ $node["NodeName"].json }} → akses output node spesifik
{{ $workflow.name }}         → nama workflow
```

---

*Week 1 done. Konsistensi > intensitas. See you di Week 2!* 🚀
