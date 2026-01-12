# Şirkete/projeye özel Whitelabel Degisiklik Ozeti

Bu dokuman, bu calismada yaptigim degisiklikleri anlatir. Burada sadece
degistirdigim kisimlar, hangi dosyada neyi neden degistirdigim ve
frontend-backend baglantisini nasil kurdugum yer alir.

## Repo Yapisi

Kaynak kodlar repo kok dizininde `open-webui-src/` altindadir. Bu dokumandaki
tum dosya yollari repo kokune gore yazilmistir.

## Amac

- Marka adini ve metinleri projeye ozel hale getirmek.
- Arayuzu sirket temasina tasimak.
- Community paylasimini varsayilan kapali hale getirmek.
- Mevcut is akisini bozmadan yalnizca marka ve tema katmani eklemek.

## Asset Degisiklikleri

Marka dosyalarini su yollara koydum:

- `open-webui-src/static/static/logo.png` (ana logo)
- `open-webui-src/static/static/favicon.png` (fallback)
- `open-webui-src/static/static/favicon-dark.png` (dark mode)
- `open-webui-src/static/static/splash.png` ve `open-webui-src/static/static/splash-dark.png`
- `open-webui-src/static/static/apple-touch-icon.png`
- `open-webui-src/static/static/web-app-manifest-192x192.png`
- `open-webui-src/static/static/web-app-manifest-512x512.png`
- `open-webui-src/static/static/favicon-96x96.png`
- `open-webui-src/static/static/favicon.svg`
- `open-webui-src/static/static/favicon.ico`

Not: `npm run build` sonrasi bu dosyalar `open-webui-src/build/static/` altina dusmeli.

## Frontend Degisiklikleri (Dosya + Yapilan Is)

- `open-webui-src/src/lib/constants.ts`
  - Uygulama adini `Projemin ismi` yaptim.
  - Dev ortaminda API ile ayni host/port kullanmasi icin base URL ayarlari.

- `open-webui-src/src/app.html`
  - `theme-color` yesil tonlara cekildi.
  - Splash ekranin renkleri projeye paletine uyarlandi.

- `open-webui-src/src/app.css`
  - projeye renk tokenlari eklendi.
  - Arka plan (gradient + pattern) ve cam efekti yuzeyler eklendi.
  - `proje-*` siniflari: `proje-shell`, `proje-sidebar`, `proje-input-surface`,
    `proje-auth-card`, `proje-hero-title` gibi yeni marka siniflari.
  - Giris (auth) ekrani ve ana ekran tipografi ritmi duzenlendi.

- `open-webui-src/src/tailwind.css`
  - Varsayilan font stack, marka tipografisine uyacak sekilde degisti.

- `open-webui-src/src/lib/components/layout/Sidebar.svelte`
  - Sol ust logo `/static/logo.png` olacak sekilde degisti.
  - `on:error` fallback ekledim; logo yoksa `favicon.png`e dusuyor.
  - Sidebar yuzeyi `proje-sidebar` sinifi ile markali hale geldi.

- `open-webui-src/src/lib/components/app/AppSidebar.svelte`
  - Uygulama sidebar logolarini `/static/logo.png` yaptim.
  - Fallback mantigi ayni sekilde eklendi.

- `open-webui-src/src/routes/auth/+page.svelte`
  - Auth sayfasindaki logo kaynagini `logo.png`e aldim.
  - Dark mode icin `favicon-dark.png`, hata olursa `favicon.png`.
  - `proje-auth-card` ile kart gorunumu eklendi.

- `open-webui-src/src/lib/components/OnBoarding.svelte`
  - Onboarding logo ve dark mode davranisi markaya uyarlandi.

- `open-webui-src/src/lib/components/chat/Placeholder.svelte`
- `open-webui-src/src/lib/components/chat/ChatPlaceholder.svelte`
  - Ana karsilama metnini `proje-hero-title` ile markali tipografiye tasidim.

- `open-webui-src/src/lib/components/chat/MessageInput.svelte`
  - Mesaj giris kutusuna `proje-input-surface` sinifi eklendi.

## Backend Ile Frontend Baglantisi

Bu baglanti iki adimla calisiyor:

1) `FRONTEND_BUILD_DIR` altindaki build klasoru backend tarafinda SPA olarak
   servis ediliyor.
2) `open-webui-src/build/static/*` icindeki ikonlar backend `static` dizinine
   kopyalaniyor.

Degisiklik yaptigim noktalar:

- `open-webui-src/backend/open_webui/main.py`
  - `FRONTEND_BUILD_DIR` varsa `SPAStaticFiles` ile `/` altindan servis eder.

- `open-webui-src/backend/open_webui/config.py`
  - `FRONTEND_BUILD_DIR/static` icindeki dosyalari `STATIC_DIR`e kopyalar.

- `open-webui-src/backend/open_webui/__init__.py`
  - `open-webui serve` calisirken `FRONTEND_BUILD_DIR` ayarlanmazsa,
    repo icindeki `open-webui-src/build/` klasorunu otomatik bulup ayarlar.

Bu sayede:

- Build dosyalari sunucuda tek dizinde tutulur.
- `/static/logo.png` gibi kaynaklar backend ile ayni host/porttan gelir.

## Community Paylasimi Varsayilan Kapali

- `open-webui-src/backend/open_webui/config.py`
  - `ENABLE_COMMUNITY_SHARING` default `false`.

UI tarafinda share menu/aksiyonlari kaldirildi:

- `open-webui-src/src/lib/components/chat/ShareChatModal.svelte`
- `open-webui-src/src/lib/components/workspace/Tools.svelte`
- `open-webui-src/src/lib/components/workspace/Prompts.svelte`
- `open-webui-src/src/lib/components/workspace/Models.svelte`
- `open-webui-src/src/lib/components/admin/Functions.svelte`
- ilgili menu dosyalari (`ToolMenu.svelte`, `PromptMenu.svelte`, `ModelMenu.svelte`,
  `FunctionMenu.svelte`)

## Metin ve Marka Temizligi

Tum arayuz metinlerinde Projemin adini kullandim:

- `open-webui-src/src/lib/i18n/locales/*/translation.json`
  - Tum dillerde marka referanslari guncellendi.
- Ayarlar, hakkinda, banner vb. kisa metinler temizlendi veya Projemin adı yapildi.

## Build ve Calistirma (Lokal)

Repo kok dizininden:

```
cd open-webui-src
npm install
npm run build

python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r backend\requirements.txt
python -m pip install -e .
open-webui serve --host 127.0.0.1 --port 8080
```

## Windows Lokal Build Yolu Ornegi

Frontend build dizinini acikca belirtmek istersen:

```
set "FRONTEND_BUILD_DIR=C:\Users\CAN\Desktop\openwebui Project\open-webui-src\build"  #bu komut backendi yeni frontende bağlar
open-webui serve --host 127.0.0.1 --port 8080
```

## Linux Deploy

1) Lokal build al:

```
cd open-webui-src
npm run build
```


2) Backend baslat:

```
export FRONTEND_BUILD_DIR="YOUR DIR"
export WEBUI_NAME="Proje İsmi"
export ENABLE_COMMUNITY_SHARING=false

open-webui serve --host 0.0.0.0 --port 8080
```

