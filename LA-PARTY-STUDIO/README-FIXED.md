# LA'PARTY STUDIO - FIXED, LANGSUNG JALAN

## Struktur (JANGAN diubah lagi)
```
LA-PARTY-STUDIO/
  backend/
    server.js       -> sudah fix: serve backend/public ATAU ../frontend
    package.json
    render-build.sh -> copy ../frontend/index.html -> public/index.html + install yt-dlp/ffmpeg
  frontend/
    index.html      -> HANYA file ini yang diedit tampilannya (CSS saja)
  Dockerfile        -> untuk Render Docker
```

## Deploy Render (pilih SALAH SATU)
### Opsi A - Node (paling gampang)
- Root Directory: backend
- Build Command: bash render-build.sh
- Start Command: node server.js
- Environment: Node 20

### Opsi B - Docker
- Root Directory: (kosong / root)
- Dockerfile Path: Dockerfile
- Render akan pakai Dockerfile di root.

## Tes
1. Logs harus ada: ✅ LA'PARTY STUDIO backend jalan di port ...
2. Buka /api/health -> {"ok":true,"ytdlp":"2026..."}
3. Buka / -> frontend glassy, header Backend: Online
4. Kalau masih Offline, di API Config kosongkan Backend URL (pakai origin yang sama).

## Kenapa kemarin error?
- Frontend di frontend/ tapi server.js cuma serve backend/public -> blank
- File glassy namanya Laparty+Studio+... bukan index.html -> tidak ke-serve
- Ada /actions 404 karena frontend preview artifact manggil API milik hosting preview, bukan /api/* milik server.js ini.
- File ini sudah diperbaiki: JS frontend HANYA manggil /api/*, tidak ada lagi /actions.
