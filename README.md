# asistenSentuh Android — Releases

Repository publik resmi khusus **rilis APK `asistenSentuh Android`** untuk mendukung fitur **Auto Updater tanpa token**.

*(Source code dan catatan teknis dikelola terpisah di repository private.)*

## Unduh Versi Terbaru (`v2.2.2-android.8`)
- **Download langsung**: [`releases/asistenSentuh-v2.2.2-android.8-debug.apk`](https://github.com/RajuLaini/asistenSentuh-android-releases/raw/main/releases/asistenSentuh-v2.2.2-android.8-debug.apk)
- **Halaman rilis**: [Releases](https://github.com/RajuLaini/asistenSentuh-android-releases/releases)

## Apa yang Baru di `v2.2.2-android.8`
- **Shortcut baru `Ctrl + Shift + F10` (Tukar Bahasa Sumber ↔ Target)**: menukar cepat bahasa sumber dan bahasa target penerjemah lalu menyimpannya dan mengumumkannya via TTS (peringatan TTS bila bahasa sumber masih *Deteksi otomatis*).

## Fitur Utama dari `v2.2.2-android.7`
- **Notepad Mandiri (`Ctrl + Shift + F7`)**: editor teks polos melayang dengan TTS mandiri tanpa TalkBack, navigasi huruf/kata/baris logis ala NVDA, Undo, Say All, `Ctrl+A/C/X/V` (baca jumlah karakter), simpan otomatis & ingat kursor terakhir, hanya `Esc` untuk kembali ke game.
- **Proxy TTS Sistem & Salin Ucapan Terakhir (`Ctrl + Shift + F11`)**: pilih **asistenSentuh TTS Proxy** di Setelan TTS sistem agar ucapan aplikasi/gim (yang memakai TTS sistem Android) dapat disalin ke clipboard dengan `Ctrl + Shift + F11` (plus opsi meneruskan ke sensor batas 200 item & Mode 4).
- **Penerjemah Clipboard Gratis (`Ctrl + Shift + F8`, `F9`, `F10`)**: 3 modul gratis tanpa API key (**Yandex Free iOS**, **Google Translate Free**, **MyMemory Free**), 94 bahasa Indonesia (+ `auto`), navigasi `Tab` (Modul → Sumber → Target) + huruf awal A–Z, menimpa clipboard & membacakan langsung hasilnya, plus cache SQLite otomatis reset saat 100 MB.

## Panduan Singkat
1. Install APK (bila Android 13+ mengunci izin Aksesibilitas: **Info Aplikasi → ⋮ → Izinkan setelan terbatas**).
2. Buka **asistenSentuh** → aktifkan **asistenSentuh - Gesture Macro & Volume** di Aksesibilitas.
3. *(Opsional untuk `Ctrl + Shift + F11`)*: di tab **Input**, pilih mesin TTS asli tujuan lalu ketuk **Setelan TTS Sistem** → pilih **asistenSentuh TTS Proxy**.
4. Untuk pembaruan berikutnya, cukup buka tab **Update** → **Cek Update → Unduh & Pasang** (tanpa GitHub Token), atau ketuk **Bagikan Link Download APK**.

## Kontrol
- **Keyboard Fisik (USB / Bluetooth)**:
  - `Ctrl + F9`: toggle Mulai / Stop (dapat direkam ulang di tab **Input**).
  - `Ctrl + F7`: pilih mode lewat panah atas/bawah (atau `0–4`), dibacakan TTS → `Enter` simpan (`Esc` batal).
  - `Ctrl + F8`: minta jumlah perulangan baru (dipandu TTS, cocok saat TalkBack mati) → `Enter` langsung jalan kembali ke game (`Esc` batal).
  - `Ctrl + Shift + F7`: hentikan macro (bila jalan) & buka Notepad mandiri (hanya `Esc` untuk menutup).
  - `Ctrl + Shift + F8`: atur penerjemah gratis (`Tab`: Modul → Bahasa Sumber → Bahasa Target, `Enter` simpan).
  - `Ctrl + Shift + F9`: terjemahkan isi clipboard, timpa kembali ke clipboard, & langsung bacakan hasilnya.
  - `Ctrl + Shift + F10`: tukar bahasa sumber ↔ bahasa target penerjemah.
  - `Ctrl + Shift + F11`: salin ucapan TTS terakhir ke clipboard.
  - `Ctrl + F10`: buka Pengaturan.
- **Tombol Volume**: tahan Vol Atas (buka Pengaturan), tahan Vol Bawah (Quick Start), tekan Vol Bawah 1× saat berjalan (STOP darurat), tekan pendek saat berhenti (volume normal).
