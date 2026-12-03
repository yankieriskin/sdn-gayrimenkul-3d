# SDN Gayrimenkul – 3D görüntüleyici

Arnavutköy'deki SDN Gayrimenkul konut binasının 3D modeli. Dışarıdan bakış ve içeride yürüyerek gezme modu var.

## Dosyalar
- `index.html` – görüntüleyici (tek sayfa, harici kütüphane yok)
- `model.json` – bina, çevre ve iç mekan geometrisi
- `walk.json` – iç mekanda yürüme için duvar, kat ve merdiven verisi
- `.nojekyll` – GitHub Pages'in dosyaları olduğu gibi sunması için

## GitHub Pages ile yayınlama
1. Bu klasördeki dosyaları bir deponun ana dizinine yükleyin.
2. Depoda **Settings → Pages** bölümüne gidin.
3. **Source: Deploy from a branch**, **Branch: main**, klasör **/ (root)** seçip kaydedin.
4. Birkaç dakika sonra sayfa `https://KULLANICI-ADI.github.io/DEPO-ADI/` adresinde açılır.

`index.html` dosyasını bilgisayarda çift tıklayarak açmak çalışmaz; tarayıcı yerel dosyadan model yüklemeye izin vermez. Sayfa bir web adresinden açılmalıdır.

## Doğrudan açılan bakışlar
Adresin sonuna eklenebilir: `#kose`, `#darulfunun`, `#orucreis`, `#rampa`, `#giris`, `#kus`.
