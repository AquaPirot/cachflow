# LUXARA Evidencija v2

Mobilna aplikacija za evidenciju projekata pergola i stakala.

## Novo u v2
- **Više stavki po projektu** — jedan dogovor može imati 2, 3, 4+ pergola/stakala
- **Rok isporuke** — uneseš broj dana ili datum, automatski progress bar
- **Upozorenja** — crveno kad istekne rok, narandžasto kad se bliži
- **Cash flow** sa brojačem prekoračenih rokova

## Instalacija na GitHub Pages

1. GitHub → **New repository** → ime `evidencija` → Public → Create
2. Klikni **uploading an existing file** → prevuci `index.html`, `manifest.json`, `sw.js`
3. **Settings → Pages** → Branch: main → Save
4. Link: `https://TVOJ-USERNAME.github.io/evidencija/`

## Na telefonu

Otvori link → Chrome meni ⋮ → "Dodaj na početni ekran"

## Backup

Podaci se čuvaju lokalno na uređaju (`localStorage`). Imaš dve opcije za zaštitu:

### 1. Lokalni backup (uvek dostupno)
U **⚙ Podešavanja** koristi **💾 Backup fajl** za export u JSON, ili **📂 Import** za vraćanje.

### 2. Auto-backup na Google Drive (preporučeno)
Podaci se automatski čuvaju u skrivenom *app folderu* tvog Google Drive-a posle svake izmene.

**Podešavanje (radi se jednom):**

1. Otvori [Google Cloud Console → Credentials](https://console.cloud.google.com/apis/credentials)
2. Napravi projekat (ako ga nemaš) → **Create Credentials → OAuth client ID**
3. Ako traži, podesi **OAuth consent screen** (tip: *External*, dodaj sebe kao test korisnika)
4. Application type: **Web application**
5. Pod **Authorized JavaScript origins** dodaj adresu aplikacije, npr.
   `https://TVOJ-USERNAME.github.io`
6. Klikni **Create** i kopiraj **Client ID** (oblik `xxxxx.apps.googleusercontent.com`)
7. U aplikaciji otvori **⚙ Podešavanja**, nalepi Client ID i klikni **Sačuvaj**
8. Klikni **☁️ Backup odmah** i odobri pristup Google nalogu

Posle toga, sa uključenim **Automatski backup**, svaka izmena se sama snima na Drive.
Na novom uređaju (isti Client ID + isti Google nalog) klikni **📥 Vrati sa Drive-a**.

> Koristi se `drive.appdata` opseg — aplikacija vidi samo svoj backup fajl, ne i ostatak tvog Drive-a.
