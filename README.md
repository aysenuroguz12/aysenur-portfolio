# proje
Test deployment
Preview Test
# Kişisel Portföy

Bu proje, Astro kullanılarak geliştirilmiş kişisel portföy web sitesidir. Site; eğitim bilgilerimi, teknik becerilerimi, projelerimi ve iletişim bilgilerimi içermektedir.

## Kullanılan Teknolojiler

- Astro
- HTML
- CSS
- Node.js
- GitHub

## Kurulum

Repoyu klonlayın:

```bash
git clone https://github.com/aysenuroguz12/proje.git
```

Proje klasörüne girin:

```bash
cd proje
```

Bağımlılıkları yükleyin:

```bash
npm install
```

Geliştirme sunucusunu başlatın:

```bash
npm run dev
```

## Build

Üretim sürümünü oluşturmak için:

```bash
npm run build
```

Projeyi önizlemek için:

```bash
npm run preview
```

## Deployment

Proje Cloudflare Pages üzerinde yayınlanmaktadır.

- Build Command: `npm run build`
- Build Output Directory: `dist`

`main` dalına yapılan her `push` işleminde otomatik olarak yeniden dağıtım gerçekleştirilir.
