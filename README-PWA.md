# myFon PWA

## Ujian cepat di komputer

Jalankan server tempatan:

```powershell
powershell -ExecutionPolicy Bypass -File .\serve-local.ps1
```

Kemudian buka:

```text
http://localhost:8080
```

`localhost` dibenarkan untuk `service worker`, jadi install prompt boleh diuji dalam browser desktop yang menyokong PWA.

## Untuk install pada telefon

Telefon biasanya perlukan laman dibuka melalui `HTTPS`.

Pilihan yang sesuai:

1. Upload folder ini ke hosting statik yang beri `HTTPS` seperti GitHub Pages, Netlify, atau Vercel.
2. Buka URL `HTTPS` itu pada telefon.
3. Pilih `Install app` atau `Add to Home Screen`.

## Nota penting

- Jika buka melalui alamat biasa tanpa `HTTPS`, butang install tidak akan muncul.
- Pada iPhone/iPad, install dibuat melalui menu `Share` > `Add to Home Screen`.
- Selepas ubah fail PWA, refresh sekali dan jika perlu buang app lama supaya cache/service worker dikemas kini.
