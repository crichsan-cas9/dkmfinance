# Adh-Dhiyaa' Finance — Endpoint Architecture aligned with Damai IV

## Fokus pembaruan
Frontend Adh-Dhiyaa' sekarang memakai pola endpoint seperti aplikasi referensi Damai IV:

```js
const CENTRAL_ENDPOINT = String(window.ADH_DHIYAA_CONFIG?.endpoint || '').trim();
const state = {
  endpoint: CENTRAL_ENDPOINT || localStorage.getItem('adhdhiyaa_manual_api') || '',
  // ...state aplikasi lainnya
};

async function api(action, payload = {}) {
  if (!state.endpoint) throw new Error('URL Google Apps Script belum diatur.');
  return jsonp({ action, payload: JSON.stringify(payload) });
}
```

Pada implementasi final, `state.endpoint` dipilih berdasarkan mode Auto/Manual:
- Auto: membaca `ADH_DHIYAA_CONFIG.endpoint` dari `config.js`.
- Manual: membaca URL yang disimpan di browser perangkat tersebut.
- Semua request JSONP memakai `state.endpoint` yang sama melalui `api(action, payload)`.

## Perbaikan koneksi
- Endpoint aktif disimpan di `state.endpoint`, mengikuti pola Damai IV.
- JSONP membaca endpoint aktif dari state, bukan konstanta `DEFAULT_API`.
- `api(action, payload)` menjadi satu pintu request API.
- Mode Auto dan Manual tetap tersedia.
- Mode Manual disimpan lokal per perangkat; Mode Auto mengikuti `config.js` Vercel.
- Setelah menyimpan mode Manual/Auto, aplikasi langsung menguji `bootstrap` dan mengaktifkan polling.
- Polling otomatis setiap 10 detik; saat tab kembali aktif, sinkronisasi dijalankan lagi.
- Listener `visibilitychange` hanya dipasang sekali.
- Waktu sinkronisasi terakhir hanya diperbarui setelah respons bootstrap berhasil.
- Tidak mengubah nama action Apps Script maupun struktur sheet.

## Konfigurasi endpoint
`config.js` sudah berisi URL Apps Script terbaru yang diberikan:

`https://script.google.com/macros/s/AKfycbwTW7NLB4lCgGthfWnm2jcrijKayDJJUGBmne2XOw5dWk5b5FhfHxHt5qcgcIfXPw_U3g/exec`

## Instalasi
1. Backup repository GitHub dan Apps Script terlebih dahulu.
2. Ganti file frontend `app.js`, `index.html`, `style.css`, dan `config.js` dengan file dalam ZIP.
3. `Code.gs` disertakan untuk kelengkapan paket; tidak perlu diubah jika backend yang sekarang sudah sama dan tes `health` serta `bootstrap` berhasil.
4. Commit dan push ke GitHub, lalu tunggu deployment Production Vercel selesai.
5. Pada perangkat bermasalah, buka Pengaturan → Koneksi Google Apps Script.
6. Coba Auto terlebih dahulu. Jika gagal, pilih Manual, masukkan URL `/exec`, lalu tekan Simpan Mode & Tes Koneksi.

## Catatan
- Mode Manual berlaku pada browser/perangkat yang mengisinya.
- Kedua mode tetap dapat menggunakan Spreadsheet yang sama selama endpoint-nya sama.
- Apps Script Web App yang dapat diakses Anyone tidak boleh dianggap sebagai endpoint rahasia; autentikasi dan otorisasi terpisah diperlukan untuk keamanan produksi.
