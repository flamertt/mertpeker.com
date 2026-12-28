# Portfolio

Tek dosyalık statik site: `index.html` (+ `Mert_Peker_CV.pdf`). Derleme adımı yok.

## GitHub Pages'e koyma

1. GitHub'da yeni bir repo aç (ör. `portfolio`) ve bu klasördeki dosyaları yükle.
2. Repo → **Settings → Pages** → Source: **Deploy from a branch**, Branch: `main` / `(root)` → Save.
3. Birkaç dakika sonra site `https://flamertt.github.io/portfolio/` adresinde açılır.

## Domain bağlama

1. Settings → Pages → **Custom domain** kutusuna domaini yaz (`mertpeker.com`, CNAME dosyası zaten klasörde) → Save.
   GitHub bunu repoya `CNAME` dosyası olarak ekler.
2. Domain sağlayıcının DNS ayarlarında:
   - Kök domain (`mertpeker.com`) için 4 adet **A** kaydı:
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `www` için **CNAME** kaydı: `flamertt.github.io`
3. DNS yayılınca (birkaç dakika–birkaç saat) Pages ayarlarında **Enforce HTTPS**'i aç.

## Güncelleme

CV değişirse `Mert_Peker_CV.pdf` dosyasını değiştirip yeniden yükle.
