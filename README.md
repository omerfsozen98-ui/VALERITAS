# VALERITAS

Kralkatili Güncesi evreninde günlük rutin, BMH/kalori sayacı, spor, kitap/dizi/anime/oyun takibi ve karakter gelişim uygulaması (**Jason Gwancuil**).

## GitHub Pages ile Kalıcı Yayınlama & Telefona Uygulama Gibi Kurma
1. `valeritas_github.zip` dosyasını bir klasöre çıkart.
2. GitHub'da **`valeritas`** adında **Public** bir repository oluştur.
3. **uploading an existing file** diyerek klasördeki **tüm dosyaları** ana dizine sürükleyip bırak ve **Commit changes** de:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-180.png`, `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`, `icon.svg`
   - `.nojekyll`
4. **Settings → Pages → Branch: `main` / `/ (root)` → Save**.
5. 1–2 dakika sonra **`https://KULLANICI_ADIN.github.io/valeritas/`** açılır.
   - **Android Chrome:** Menü (**⋮**) → **Uygulamayı yükle**
   - **iPhone Safari:** Paylaş → **Ana Ekrana Ekle**

## Veri Güvenliği
Uygulama verileri tarayıcının `localStorage` alanına kaydedilir. Ara sıra üstteki **Yedekle** butonuyla `.json` yedeği alabilir, **Yükle** ile istediğin cihaza aktarabilirsin.
