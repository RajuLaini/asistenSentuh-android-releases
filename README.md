# asistenSentuh Android — Releases

Repository publik resmi khusus **rilis APK `asistenSentuh Android`** untuk mendukung fitur **Auto Updater tanpa token**.

*(Source code dan catatan teknis dikelola terpisah di repository private.)*

## Unduh Versi Terbaru (`v2.2.2-android.9`)
- **Download langsung**: [`releases/asistenSentuh-v2.2.2-android.9-debug.apk`](https://github.com/RajuLaini/asistenSentuh-android-releases/raw/main/releases/asistenSentuh-v2.2.2-android.9-debug.apk)
- **Halaman rilis**: [Releases](https://github.com/RajuLaini/asistenSentuh-android-releases/releases)

## Apa yang Baru di `v2.2.2-android.9`
- **Perbaikan permanen TTS internal & Proxy TTS**: auto-timeout `5 detik`, deteksi otomatis `speak()` gagal/mati + retry 1×, `shutdown()` bersih saat gagal init, retry otomatis `downstream` di `ProxyTtsService`, **default Volume Aksesibilitas** (seimbang dengan TalkBack), tombol **Tes / Restart TTS Internal** di tab **Input**, serta dialog `Ctrl + F7`/`F8` selalu bersuara lewat TTS.
- **Peningkatan `Ctrl + F7` (Mode + Pukulan `t`)**: tekan **`Tab`** di pemilih mode untuk mengatur jumlah pukulan `t` (opsional; bila tidak diubah tetap default).
- **Shortcut baru `Ctrl + Shift + F12`**: mengucapkan waktu saat ini serta persentase baterai & status pengisian daya.
- **Fitur baru `Ctrl + F12` (Kalkulator Mandiri)**: dialog melayang TTS mandiri dengan riwayat persisten (`Enter` hitung, panah atas/bawah riwayat, `Ctrl+C/V/L/A`, `Esc` kembali ke game).

## Panduan Singkat
1. Install APK (bila Android 13+ mengunci izin Aksesibilitas: **Info Aplikasi → ⋮ → Izinkan setelan terbatas**).
2. Buka **asistenSentuh** → aktifkan **asistenSentuh - Gesture Macro & Volume** di Aksesibilitas.
3. *(Opsional untuk `Ctrl + Shift + F11`)*: di tab **Input**, pilih mesin TTS asli tujuan lalu ketuk **Setelan TTS Sistem** → pilih **asistenSentuh TTS Proxy**.
4. Untuk pembaruan berikutnya, cukup buka tab **Update** → **Cek Update → Unduh & Pasang** (tanpa GitHub Token), atau ketuk **Bagikan Link Download APK**.

## Kontrol
- **Keyboard Fisik (USB / Bluetooth)**:
  - `Ctrl + F9`: toggle Mulai / Stop (dapat direkam ulang di tab **Input**).
  - `Ctrl + F7`: pilih mode (`0–4` / panah atas-bawah) + `Tab` ubah jumlah pukulan `t` → `Enter` simpan (`Esc` batal).
  - `Ctrl + F8`: minta jumlah perulangan baru (dipandu TTS, cocok saat TalkBack mati) → `Enter` langsung jalan kembali ke game (`Esc` batal).
  - `Ctrl + Shift + F7`: hentikan macro (bila jalan) & buka Notepad mandiri (hanya `Esc` untuk menutup).
  - `Ctrl + Shift + F8`: atur penerjemah gratis (`Tab`: Modul → Bahasa Sumber → Bahasa Target, `Enter` simpan).
  - `Ctrl + Shift + F9`: terjemahkan isi clipboard, timpa kembali ke clipboard, & langsung bacakan hasilnya.
  - `Ctrl + Shift + F10`: tukar bahasa sumber ↔ bahasa target penerjemah.
  - `Ctrl + Shift + F11`: salin ucapan TTS terakhir ke clipboard.
  - `Ctrl + F12`: buka kalkulator mandiri TTS.
  - `Ctrl + Shift + F12`: ucapkan waktu & persentase baterai.
  - `Ctrl + F10`: buka Pengaturan.
- **Tombol Volume**: tahan Vol Atas (buka Pengaturan), tahan Vol Bawah (Quick Start), tekan Vol Bawah 1× saat berjalan (STOP darurat), tekan pendek saat berhenti (volume normal).
