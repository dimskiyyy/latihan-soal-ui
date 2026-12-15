# Latihan Soal UI — PWA + Sinkronisasi Cloud GitHub

Folder ini berisi file statis siap pakai untuk di-publish ke **GitHub Pages** agar bisa dibuka di **iPhone (Safari / Add to Home Screen)** dari mana saja dan tersinkronisasi otomatis dengan aplikasi Mac **Latihan Soal UI.app** lewat **GitHub Gist privat**.

## 1. Upload ke Repository GitHub & Aktifkan GitHub Pages

1. Buat repository baru di GitHub (misalnya `latihan-soal-ui`, bisa *Public* atau *Private* jika akun mendukung GitHub Pages untuk repo privat).
2. Upload seluruh isi folder `github-pwa` ini ke branch `main`:
   - **Via Terminal:**
     ```bash
     cd "/Users/dimasbagus/Latihan Soal UI/github-pwa"
     git init
     git branch -M main
     git add .
     git commit -m "Deploy Latihan Soal UI PWA"
     git remote add origin https://github.com/<USERNAME>/<NAMA-REPO>.git
     git push -u origin main
     ```
   - **Atau via Web GitHub:** klik **uploading an existing file**, lalu tarik seluruh isi folder `github-pwa` (termasuk file `.nojekyll` dan folder `img`).
3. Di repository GitHub tersebut, buka **Settings → Pages**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` dan folder `/ (root)` → **Save**
4. Tunggu 1–2 menit hingga muncul URL GitHub Pages kamu, misalnya:
   `https://<USERNAME>.github.io/<NAMA-REPO>/`

## 2. Buat GitHub Token (Scope `gist` saja)

1. Buka [https://github.com/settings/tokens](https://github.com/settings/tokens) → **Generate new token (classic)**.
2. Isi Note bebas (mis. `Latihan Soal UI Sync`), atur Expiration sesuai keinginan, lalu **centang hanya `gist`** (tidak perlu izin repo lain).
3. Klik **Generate token** dan salin token (`ghp_...`).

## 3. Hubungkan Mac & iPhone (Sekali Setup)

1. Buka **Latihan Soal UI.app** di Mac → pada kartu **☁️ Sinkronisasi Cloud (GitHub Gist)** di Beranda:
   - Tempel **GitHub Token (`gist`)**.
   - Isi **URL GitHub Pages** kamu (`https://<USERNAME>.github.io/<NAMA-REPO>/`).
   - Klik **Hubungkan Cloud Sync** (aplikasi otomatis membuat/menemukan Gist privat `latihan-soal-ui-progress.json`).
2. Klik **Buat QR Pairing iPhone**, lalu scan QR tersebut pakai **Kamera iPhone** → buka di **Safari**.
   - Token dan Gist ID otomatis tersimpan di iPhone dan langsung terhapus dari address bar.
3. Di Safari iPhone, ketuk **Share (kotak panah atas) → Add to Home Screen** agar muncul sebagai aplikasi penuh dan tetap bisa dipakai offline.

> **Catatan:** Jangan bagikan Link/QR Pairing ke orang lain karena berisi token GitHub Gist pribadimu.
