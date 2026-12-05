# 🎨 Portfolio Website Preview

Siteniz başarıyla kuruldu ve canlı çalışıyor! İşte görebileceğiniz bölümler:

## 📋 Site Bölümleri

### 1. **Hero Section (Başlık)**
- Adınız ve unvanınız: **Emre Balıkçı - Data & AI Enthusiast**
- Meslekler: Software Engineer, Data Scientist, AI Researcher
- Konum: Turkey
- Sosyal medya linkleriniz (GitHub, LinkedIn, Twitter/X)

### 2. **About Section**
- **Başlık:** "Building data-driven solutions and exploring AI."
- **Açıklama:** Kişisel biyografi ve yetenekleriniz hakkında
- **Tracks (Bölümler):**
  - Engineering - Build robust systems and applications
  - Data Science - Transform data into insights
  - Open Source - Contribute and collaborate

### 3. **Projects Section**
- Proje göstergeleri/kartları
- Örnek proje: "Example Project" (düzenleyebilirsiniz)
- Yeni projeler eklemek için: `hugo new content projects/project-name.md`

### 4. **Articles / News Section**
- Blog yazıları ve makaleler
- Örnek: "Getting Started with Hugo" (2024-12-05)
- Yeni yazı eklemek için: `hugo new content posts/post-name.md`

### 5. **Contact Section**
- İletişim formu
  - Email alanı
  - Amaç seçimi (Collaboration, Question, Project, Speaking, Other)
  - Ek bilgi text alanı
  - Gönder butonu
- Alternatif iletişim yolları (LinkedIn, X)

### 6. **Footer**
- Telif Hakkı: Copyright reserved · Emre Balıkçı · 2026
- Yapı bilgisi: Built with Hugo · freaky theme by Sanjay Pahari

## 🎯 Tema Özellikleri

✨ **Modern Dark Design** - Çekici koyu temeli ve mavi vurgu renkleri
🎨 **Responsive** - Tüm cihazlarda güzeldi görünüyor
⚡ **Hızlı** - Hugo ile yapıldığı için çok hızlı yükleniyor
🎪 **Animated Avatars** - Profil görselleri için animasyonlu alan

## 🔧 Özelleştirme Önerileri

### 1. Avatar Resimleri Ekleyin
Şu klasöre yüksek kaliteli resimlerinizi koyun:
```
static/images/
  - avatar1.jpg
  - avatar2.jpg
  - code_avatar_1.jpg
  - code_avatar_2.jpg
  - data_avatar_1.jpg
  - data_avatar_2.jpg
  - opensource_avatar_1.jpg
  - opensource_avatar_2.jpg
```

### 2. İçerik Ekleyin
```bash
# Yeni blog yazısı
hugo new content posts/my-first-post.md

# Yeni proje
hugo new content projects/my-project.md

# Yeni makale
hugo new content articles/my-article.md
```

### 3. Renk Şemasını Değiştirin
`hugo.toml` dosyasında:
```toml
[params.style]
  accentColor = "#0066cc"  # Mavi (şu anki)
  # Diğer seçenekler:
  # "#d9554e" - Kırmızı
  # "#2ecc71" - Yeşil
  # "#f39c12" - Turuncu
```

### 4. Sosyal Medya Linklerini Güncelleyin
`hugo.toml` dosyasında [params.social] bölümü:
```toml
[params.social]
  github = "https://github.com/your-username"
  linkedin = "https://linkedin.com/in/your-username"
  twitter = "https://x.com/your-username"
  instagram = "https://instagram.com/your-username"
  facebook = "https://facebook.com/your-username"
```

## 📊 Teknik Bilgiler

| Özellik | Değer |
|---------|-------|
| **Static Site Generator** | Hugo v0.165.0+ |
| **Tema** | Freaky (freaktopus/hugo-theme-freaky) |
| **Domain** | emrebalikci.com |
| **Hosting** | GitHub Pages |
| **Build Tool** | GitHub Actions |
| **CSS** | Modern, Responsive |
| **JavaScript** | Minimal, Fast |

## 🚀 Deployment Durum

✅ Local Development: Çalışıyor (http://localhost:1313/)
⏳ GitHub Push: Bekleniyor (git push origin master)
⏳ GitHub Pages: Aktif olacak (push sonrası)
⏳ Custom Domain: Aktif olacak (DNS ayarları yapıldıktan sonra)

## 📝 Sonraki Adımlar

1. **GitHub'a Push Etmek:**
   ```bash
   cd /Users/emrebalikci/Documents/emrebalikci.github.io
   git push origin master
   ```

2. **GitHub Pages Ayarlarını Kontrol Etmek:**
   - Repository Settings → Pages
   - Branch: `gh-pages` seçili olmalı
   - Custom domain: `emrebalikci.com` girin

3. **DNS Ayarlarını Yapmak:**
   DNS sağlayıcınızda A recordları ve CNAME ekleyin

4. **İçerik Eklemeye Başlamak:**
   - Projelerinizi ekleyin
   - Blog yazılarınızı yayınlayın
   - Hakkınızda bölümünü güncelleyin

## 💡 İpuçları

- **Local Testing:** `hugo server -D` komutunu kullanarak değişiklikleri gerçek zamanlı görün
- **Static Build:** `hugo` komutu ile production-ready dosyalar oluşturun
- **Theme Customization:** Tema öğelerini `layouts/` klasöründe override edebilirsiniz
- **Markdown:** İçerik dosyalarında standart Markdown kullanın

---

**Siteniz hazır! 🎉 Şimdi GitHub'a push etmek ve canlıya almak için son adımı atabilirsiniz.**

For detailed information, see [README.md](README.md) and [SETUP_GUIDE.md](SETUP_GUIDE.md)
