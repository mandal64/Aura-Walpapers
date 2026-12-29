# Aura — GitHub Pages Duvar Kağıdı Sitesi

Eklediğin her görsel `images/` klasörüne ve `wallpapers.json` dosyasına kaydedilir; siteye giren herkes görselleri anında görüp orijinal kalitede ve doğru uzantıyla indirebilir.

## Kurulum (1 Kez Yapılır)
1. Bu klasördeki tüm dosyaları (`index.html`, `wallpapers.json`, `.nojekyll`, `images/`, `.github/`) GitHub deponun ana dizinine yükle.
2. **Settings → Pages** → **Branch: `main` / `(root)`** seçip kaydet.
3. **Settings → Actions → General → Workflow permissions** bölümünden **Read and write permissions** seçeneğini açıp kaydet.

## Görsel Eklemenin 2 Yolu

### Yöntem 1: Doğrudan Site Üzerinden (Önerilen)
1. Sağ üstteki **kilit (🔒)** ikonuna tıkla → **Erişim** sekmesine geç.
2. GitHub kullanıcı adı ve depo adı otomatik doldurulur (değilse yaz).
3. GitHub'da **Settings → Developer settings → Personal access tokens → Fine-grained tokens** bölümünden bu depo için **Contents: Read and write** izinli bir token oluşturup yapıştır ve **Doğrula**'ya bas.
4. Artık **Ekle** sekmesinden tekli veya çoklu görsel yüklediğinde dosyalar doğrudan GitHub depona (`images/`) yüklenir, `wallpapers.json` güncellenir ve herkesin ekranında görünür.
5. **Yönet** sekmesinden sildiğin görseller hem `wallpapers.json`'dan hem de `images/` klasöründen kalıcı olarak silinir.

### Yöntem 2: Doğrudan GitHub `images/` Klasörüne Yükleme
- `images/` klasörüne görsel yüklemen yeterli (alt klasör açarsan kategori otomatik atanır, örn: `images/Uzay/samanyolu.png`).
- `.github/workflows/sync-images.yml` görselin gerçek çözünürlüğünü (`4K`, `2K`, `1080p`, `Ultrawide`) okuyup `wallpapers.json` dosyasını otomatik günceller.
