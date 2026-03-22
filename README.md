# LUXARA Evidencija

Mobilna aplikacija za evidenciju pergola i stakala sa cash flow pregledom.

## Instalacija na GitHub Pages

### 1. Napravi GitHub repo
- Idi na github.com → **New repository**
- Ime: `evidencija` (ili šta hoćeš)
- Public repo
- **Create repository**

### 2. Upload fajlove
- Klikni **uploading an existing file**
- Prevuci sva 3 fajla: `index.html`, `manifest.json`, `sw.js`
- Klikni **Commit changes**

### 3. Uključi GitHub Pages
- Idi u **Settings** → **Pages**
- Source: **Deploy from a branch**
- Branch: **main**, folder: **/ (root)**
- Klikni **Save**
- Za 1-2 minuta sajt je živ na: `https://TVOJ-USERNAME.github.io/evidencija/`

### 4. Instaliraj na telefon
- Otvori link u Chrome-u na telefonu
- Tapni ⋮ meni → **Add to Home Screen** (ili **Dodaj na početni ekran**)
- Aplikacija se otvara kao full screen, bez browser bara

## Korišćenje

- **Kartice** — brzi pregled, tapni za editovanje
- **Tabela** — kompaktan tabelarni pregled
- **+ Novi** — dodaj novu stavku
- **Cash Flow** — automatski obračun na dnu
- **Export CSV** — izvezi za Excel
- **Backup JSON** — sačuvaj kopiju podataka
- **Import JSON** — vrati podatke iz backup-a

## Napomene

- Podaci se čuvaju u localStorage browsera na telefonu
- Radi OFFLINE nakon prvog otvaranja
- Redovno pravi backup (Export JSON) za svaki slučaj
