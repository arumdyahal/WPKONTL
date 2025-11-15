# INTIM Token Miniapp

Miniapp statis yang menampilkan price / liquidity / 24h volume via DexScreener proxy.

[![Deploy to Vercel](https://vercel.com/button)](https://vercel.com/new/git/external?repository-url=https://github.com/arumdyahal/miniapwp)

## Cara deploy (1-klik)
1. Klik tombol **Deploy to Vercel** di atas.  
2. Login ke Vercel (GitHub account).  
3. Pada halaman Import:
   - Pilih repo `arumdyahal/miniapwp` (sudah terisi).
   - **Framework Preset**: Other
   - **Build Command**: *kosongkan*
   - **Output Directory**: *kosongkan*
4. Klik **Deploy**.

## Verifikasi setelah deploy
- Manifest: `https://<your-app>.vercel.app/.well-known/farcaster.json` (harus 200)  
- API: `https://<your-app>.vercel.app/api/token?address=0x4dfbac50ed68b44abbfa463a24173072ad3d0f27` (harus return JSON)  
- Halaman utama: `https://<your-app>.vercel.app` (harus menampilkan price/liquidity/volume)

Jika butuh saya cek setelah kamu deploy, kirim link deploymentnya di sini.
