# emrebalikci.com

Kişisel blog sitesi - Hugo ile yapılmıştır ve hugo-goa teması kullanmaktadır.

## Kurulum

### Gereksinimler
- Hugo (en az v0.154.3)
- Git

### Yerel Kurulum

```bash
# Depoyu klonlayın
git clone https://github.com/yourusername/emrebalikci.com.git
cd emrebalikci.com

# Tema için alt modülü güncelleyin
git submodule update --init --recursive

# Geliştirme sunucusunu başlatın
hugo server
```

Siteniz http://localhost:1313/ adresinden erişilebilir olacaktır.

## Proje Yapısı

```
.
├── archetypes/        # İçerik şablonları
├── content/           # Blog yazıları ve sayfalar
│   ├── posts/        # Blog yazıları
│   ├── about/        # Hakkında sayfası
│   └── projects/     # Projeler sayfası
├── layouts/          # Özel layout dosyaları (isteğe bağlı)
├── static/           # Statik dosyalar (resimler, CSS, JS)
├── themes/           # Temalar
│   └── hugo-goa/     # Hugo-goa teması
└── hugo.toml         # Ana konfigürasyon dosyası
```

## İçerik Oluşturma

### Yeni Blog Yazısı

```bash
hugo new content/posts/yazinin-adi.md
```

### Yeni Sayfa

```bash
hugo new content/about/_index.md
```

## Derleme (Build)

Üretim için siteyi derlemek için:

```bash
hugo
```

Çıkış `public/` dizininde oluşturulacaktır.

## Deployment - emrebalikci.com'a Yayınlama

### Option 1: GitHub Pages

1. Depoyu GitHub'a gönderin
2. `gh-pages` dalı oluşturun
3. Settings -> Pages -> Source: Deploy from branch (gh-pages)
4. `.github/workflows/hugo.yml` dosyası oluşturun:

```yaml
name: Build and Deploy

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
        with:
          submodules: recursive
      
      - uses: actions/setup-go@v4
        with:
          go-version: 1.21
      
      - run: |
          curl -L https://github.com/gohugoio/hugo/releases/download/v0.165.0/hugo_extended_0.165.0_Linux-x86_64.tar.gz | tar xz
          ./hugo
      
      - name: Deploy
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./public
```

### Option 2: Netlify

1. Depoyu GitHub'a gönderin
2. [Netlify](https://netlify.com) sayfasına gidin ve GitHub ile bağlantı yapın
3. Build ayarları:
   - Build command: `hugo`
   - Publish directory: `public`
4. DNS ayarlarında emrebalikci.com'u Netlify sunucularına yönlendirin

### Option 3: Custom Server

1. SSH üzerinden sunucunuza bağlanın
2. Depoyu klonlayın ve çekin:

```bash
git clone --recursive https://github.com/yourusername/emrebalikci.com.git
cd emrebalikci.com
hugo
```

3. `public/` dizinini web sunucunuza (Nginx/Apache) konfigüre edin

## Temel Özelleştirmeler

### Renk Şeması Değiştirme

`hugo.toml` dosyasında `[params]` bölümüne ekleyin:

```toml
[params.extra]
# Arka plan rengi, yazı rengi vs. özelleştirmeler
```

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

1. `static/` dizinine profil resminizi (`profile.png`) koyun
2. `hugo.toml` dosyasında ayarlayın:

```toml
[params]
authorimage = "profile.png"
```

## Temel Ayarlar

`hugo.toml` dosyasında ana ayarlar:

- `baseURL`: Sitenizin URL adresi
- `title`: Sitenin başlığı
- `author`: Yazar adı
- `description`: Site açıklaması

## Yardım

- [Hugo Dokümantasyonu](https://gohugo.io/documentation/)
- [Hugo-goa Teması](https://github.com/shenoydotme/hugo-goa)

## Lisans

Tema MIT Lisansı altında. İçerik: © 2026 Emre Balıkçı
