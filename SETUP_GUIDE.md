# 🚀 GitHub Pages & Hugo Setup - Kurulum Tamamlandı!

## ✅ Yapılan İşlemler

1. **Hugo Sitesi Oluşturuldu**
   - Yeni Hugo projesi başlatıldı
   - Freaky teması klonlandı ve entegre edildi

2. **Konfigürasyon Yapıldı**
   - `hugo.toml` - Kişisel bilgiler ve ayarlarla özelleştirildi
   - Domain ayarı: emrebalikci.com
   - Sosyal medya linkleriniz eklendi

3. **GitHub Pages Hazırlığı**
   - `static/CNAME` - Custom domain dosyası oluşturuldu
   - GitHub Actions workflow - Otomatik deployment için `.github/workflows/hugo.yml` oluşturuldu
   - `.gitignore` - Hugo-specific dosyalar hariç tutulması ayarlandı

4. **İçerik Örnekleri Eklendi**
   - Örnek blog yazısı: `content/posts/welcome.md`
   - Örnek proje: `content/projects/example-project.md`
   - Örnek makale: `content/articles/hugo-intro.md`

5. **Dokümantasyon Oluşturuldu**
   - `README.md` - Tüm setup ve kullanım rehberi

## 📋 Sonraki Adımlar

### 1️⃣ GitHub'a Push Etmek
```bash
cd /Users/emrebalikci/Documents/emrebalikci.github.io
git push origin master
```

**Not:** HTTPS ile push edemiyorsanız, GitHub personal access token kullanabilirsiniz:
- https://github.com/settings/tokens adresinden yeni token oluşturun
- Scope: `repo`, `workflow`
- Token'ı terminal'e yapıştırdığınızda password yerine kullanın

### 2️⃣ GitHub Pages Ayarlarını Kontrol Etmek

1. GitHub'da repository açın: https://github.com/emrebalikci/emrebalikci.github.io
2. **Settings** → **Pages** bölümüne gidin
3. **Build and deployment** kısmında:
   - Source: `Deploy from a branch` seçili olmalı
   - Branch: `gh-pages` seçilmiş olmalı (workflow tarafından otomatik oluşturulacak)
   - Custom domain: `emrebalikci.com` girin

### 3️⃣ Domain Ayarlarını Yapılandırmak

DNS sağlayıcınızda (GoDaddy, Namecheap vb) şu A recordlarını ekleyin:

```
Type  Name     Value
A     @        185.199.108.153
A     @        185.199.109.153
A     @        185.199.110.153
A     @        185.199.111.153
CNAME www      emrebalikci.github.io
```

### 4️⃣ Sitenizi Özelleştirmek

#### Avatar Resimleri Eklemek:
1. İyi kalitede resimleri `static/images/` klasörüne koyun
2. `hugo.toml` dosyasında ayarları güncelleyin:
```toml
[params.hero]
  avatar1 = "images/your-image-1.jpg"
  avatar2 = "images/your-image-2.jpg"
```

#### Sosyal Medya Linklerini Güncellemek:
`hugo.toml` dosyasında [params.social] kısmını düzenleyin

#### Projelerinizi Eklmek:
```bash
hugo new content projects/my-amazing-project.md
```

Sonra `content/projects/my-amazing-project.md` dosyasını düzenleyin.

## 📱 Yerel Olarak Test Etmek

```bash
# Geliştirme sunucusunu başlat
hugo server -D

# Tarayıcınızda açın
# http://localhost:1313
```

## 🔧 Önemli Dosyalar

| Dosya | Amaç |
|-------|------|
| `hugo.toml` | Ana konfigürasyon |
| `static/CNAME` | Custom domain ayarı |
| `.github/workflows/hugo.yml` | Otomatik deployment |
| `content/` | Site içeriği |
| `themes/freaky/` | Tema dosyaları |

## 🎨 Tema Özelleştirme

Temanın renklerini değiştirmek için `hugo.toml` dosyasında:

```toml
[params.style]
  accentColor = "#0066cc"  # Mavi
  # Diğer renkler: #d9554e (kırmızı), #2ecc71 (yeşil) vb.
```

## ✨ Son Notlar

- GitHub Actions workflow push'tan sonra otomatik çalışacak
- İlk deployment 5-10 dakika içinde tamamlanacak
- Siteniz https://emrebalikci.com adresinde canlı olacak
- Her push'ta site otomatik olarak rebuild edilecek

Sorularınız varsa, theme deposunun README'sini kontrol edebilirsiniz:
👉 https://github.com/freaktopus/hugo-theme-freaky

**Başarılar! 🎉**
