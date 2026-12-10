# emrebalikci.com - Deployment ve Yapılandırma Kılavuzu

## ✅ Tamamlanan Kurulum

Hugo sitesi başarıyla kurulmuştur ve şu bileşenler hazırdır:

### 1. **Hugo Proje Yapısı**
- ✅ Hugo projesi oluşturuldu
- ✅ hugo-goa teması git submodule olarak eklendi
- ✅ İçerik dizinleri (posts, about, projects) hazır
- ✅ Temel konfigürasyon (hugo.toml) yapılandırıldı

### 2. **Konfigürasyon**
```toml
baseURL = 'https://emrebalikci.com/'
title = 'Emre Balıkçı'
locale = 'tr'
theme = 'hugo-goa'
```

### 3. **İçerik**
- ✅ About (Hakkımda) sayfası
- ✅ Sample blog yazısı
- ✅ Projects (Projeler) placeholder

### 4. **Üretim Dosyaları**
- ✅ `public/` dizini oluşturuldu (derleme çıktısı)
- ✅ Tüm sayfalar HTML olarak derlenmiştir

---

## 🚀 Dağıtım (Deployment) Seçenekleri

### **Seçenek 1: GitHub Pages (Önerilen - Ücretsiz)**

#### Adım 1: GitHub Deposu Oluştur
```bash
# GitHub'da yeni bir "emrebalikci.com" veya "emrebalikci-com" deposu oluşturun
# (veya isim ne olursa olsun, önemli değil)

cd /Users/emrebalikci/Desktop/emrebalikci.com

# Remote URL'i ekleyin (kendi GitHub username'inizi kullanın)
git remote add origin https://github.com/YOUR_USERNAME/emrebalikci.com.git
git branch -M main
git push -u origin main
```

#### Adım 2: GitHub Actions Workflow Oluştur
1. `.github/workflows/` klasörü oluşturun
2. `hugo.yml` dosyası oluşturun:

```yaml
name: Build and Deploy Hugo

on:
  push:
    branches:
      - main

jobs:
  build-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive
          fetch-depth: 0

      - name: Setup Hugo
        uses: peaceiris/actions-hugo@v2
        with:
          hugo-version: '0.165.0'
          extended: true

      - name: Build
        run: hugo --minify

      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v4
        if: github.ref == 'refs/heads/main'
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./public
          cname: emrebalikci.com
```

#### Adım 3: Domain Ayarlaması
1. GitHub deposu → Settings → Pages
2. "Source" = "Deploy from a branch" seçin
3. Branch = `gh-pages` ve folder = `/ (root)` seçin
4. Custom domain = `emrebalikci.com` girin
5. "Enforce HTTPS" işaretleyin

#### Adım 4: Domain DNS Ayarlaması
Domain sağlayıcınızda (GoDaddy, Namecheap, vb.) DNS ayarlarını şöyle yapılandırın:

**A Records:**
```
@ (or emrebalikci.com)  → 185.199.108.153
                        → 185.199.109.153
                        → 185.199.110.153
                        → 185.199.111.153
```

**CNAME Record:**
```
www → emrebalikci.com (or YOUR_USERNAME.github.io)
```

---

### **Seçenek 2: Netlify (Çok Kolay - Ücretsiz)**

#### Adım 1: Netlify'e Bağlan
1. [netlify.com](https://netlify.com) sayfasına gidin
2. "Connect to Git" tıklayın
3. GitHub hesabınızı bağlayın
4. `emrebalikci.com` deposini seçin

#### Adım 2: Build Ayarları
- **Build command:** `hugo`
- **Publish directory:** `public`

#### Adım 3: Domain Yönlendirme
Netlify dashboard → Site settings → Domain settings → "Add custom domain"
- `emrebalikci.com` ekleyin
- Nameservers'ı domain sağlayıcınızda ayarlayın (Netlify'nin verdiği adresleri)

---

### **Seçenek 3: Vercel (GitHub ile Entegre)**

1. [vercel.com](https://vercel.com) sayfasına gidin
2. GitHub ile giriş yapın
3. Depoyu seçin
4. Build settings:
   - Framework: Hugo
   - Build command: `hugo`
   - Output: `public`

---

### **Seçenek 4: Kendi Sunucuda (VPS/Dedicated)**

#### SSH Erişimi ile Dağıtım
```bash
# Sunucunuzda
ssh user@your-server.com

# Depoyu klonlayın
git clone --recursive https://github.com/YOUR_USERNAME/emrebalikci.com.git
cd emrebalikci.com

# Derleyin
hugo

# Nginx/Apache'ye kopyalayın
sudo cp -r public/* /var/www/html/emrebalikci.com/

# Izinleri ayarlayın
sudo chown -R www-data:www-data /var/www/html/emrebalikci.com/
```

#### Nginx Konfigürasyonu Örneği
```nginx
server {
    listen 80;
    listen [::]:80;
    
    server_name emrebalikci.com www.emrebalikci.com;
    root /var/www/html/emrebalikci.com;
    
    index index.html;
    
    location / {
        try_files $uri $uri/ =404;
    }
    
    # SSL (Let's Encrypt)
    # certbot certonly --nginx -d emrebalikci.com -d www.emrebalikci.com
}
```

---

## 🛠️ Yerel Geliştirme Ortamı

### Geliştirme Sunucusunu Başlat
```bash
cd /Users/emrebalikci/Desktop/emrebalikci.com
hugo server -D
```

Erişim: http://localhost:1313

### Yeni İçerik Oluştur
```bash
# Blog yazısı
hugo new content/posts/baslik.md

# Sayfa
hugo new content/pages/sayfa-adi.md

# Proje
hugo new content/projects/proje-adi.md
```

---

## 📝 İçerik Yazma

### Front Matter Format
```markdown
---
title: "Yazı Başlığı"
date: 2024-01-15T10:30:00Z
description: "Yazının açıklaması"
tags: ["tag1", "tag2"]
categories: ["Kategori"]
draft: false
---

# Makale İçeriği

Markdown formatında yazınızı yazın...
```

---

## 🔧 Temel Özelleştirmeler

### Renk ve Tasarım
`themes/hugo-goa/static/css/` dosyalarını özelleştirin

### Sosyal Medya Linkleri
`hugo.toml` dosyasında `[params.social]` bölümü:
```toml
[params.social]
github = "emrebalikci"
linkedin = "emrebalikci"
twitter = "emrebalikci"
email = "emre@emrebalikci.com"
```

### Profil Resmi
1. `static/` klasörüne resim ekleyin (örn: `profile.png`)
2. `hugo.toml` dosyasında ayarlayın:
```toml
[params]
authorimage = "profile.png"
```

---

## ✨ Sonraki Adımlar

1. **GitHub'a Yükleyin**
   ```bash
   git push origin main
   ```

2. **Deployment Seçeneğini Belirleyin** (yukarıdan birini seçin)

3. **Custom Domain Ayarlayın**

4. **İçerik Yazmaya Başlayın!** 🎉

---

## 📚 Kaynaklar

- [Hugo Resmi Dokümantasyonu](https://gohugo.io/documentation/)
- [Hugo-goa Teması Deposu](https://github.com/shenoydotme/hugo-goa)
- [GitHub Pages Dokümantasyonu](https://docs.github.com/en/pages)
- [Netlify Dokümantasyonu](https://docs.netlify.com/)

---

## 🆘 Sorun Giderme

### "git submodule" hatası
```bash
git submodule update --init --recursive
```

### Tema yüklenmemiş görünüyorsa
```bash
rm -rf themes/hugo-goa
git submodule add https://github.com/shenoydotme/hugo-goa.git themes/hugo-goa
```

### "public" dizini temizleme
```bash
rm -rf public/
hugo
```

---

**Başarılı dağıtımlar için iyi şanslar! 🚀**
