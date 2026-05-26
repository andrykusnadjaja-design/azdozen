# 🛠️ Projects

Folder ini buat nyimpen export workflow JSON dari n8n.

## Struktur

```
projects/
├── week-01-hello-world/
│   ├── workflow.json
│   ├── README.md
│   └── screenshots/
├── week-02-daily-quote/
│   └── ...
```

## Cara Export Workflow

Di n8n: **Workflow menu → Download** → simpan `.json` di folder week yang sesuai.

## Cara Import Kembali

Di n8n: **Import from File** → pilih `.json`.

## Tips

- **Jangan commit credentials.** Selalu strip dulu API keys sebelum push ke GitHub.
- Tambahkan README per project: apa fungsinya, cara setup, screenshot hasil.
- Pakai naming convention: `week-NN-deskripsi-singkat`.
