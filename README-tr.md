# Learnity App

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Express.js-404D59?style=for-the-badge&logo=express&logoColor=white" alt="Express.js" />
  <img src="https://img.shields.io/badge/EJS-8BC34A?style=for-the-badge&logo=ejs&logoColor=white" alt="EJS" />
  <img src="https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
</p>

<p align="center">
  <b>🎓 Yapay Zeka Destekli Öğrenme Yönetim Web Uygulaması</b><br>
  Akıllı çalışma planlama, not yönetimi ve AI destekli öğrenme için etkileşimli web arayüzü
</p>

<p align="center">
  <a href="README.md">English README</a> | <a href="#ozellikler">Özellikler</a> | <a href="#kurulum">Kurulum</a> | <a href="#ekran-goruntuleri">Ekran Görüntüleri</a>
</p>

---

## 📋 İçindekiler

- [Hakkında](#hakkinda)
- [Özellikler](#ozellikler)
- [Teknolojiler](#teknolojiler)
- [Kurulum](#kurulum)
- [Ortam Değişkenleri](#ortam-degiskenleri)
- [Proje Yapısı](#proje-yapisi)
- [İstemci Mimarisi](#istemci-mimarisi)
- [API Entegrasyonu](#api-entegrasyonu)
- [Lisans](#lisans)

---

## 🎯 Hakkında

**Learnity App**, Learnity öğrenme platformunun web uygulaması ön yüzüdür. Çalışma materyallerini yönetmek, not almak, konuları organize etmek ve yapay zeka destekli öğrenme yardımından yararlanmak için etkileşimli bir kullanıcı arayüzü sağlar. Uygulama, sorunsuz bir öğrenme deneyimi sunmak için [Learnity API](../learnity-api) ile iletişim kurar.

---

## ✨ Özellikler

### 🎨 Kullanıcı Arayüzü
- **EJS Şablonları**: Sunucu tarafında işlenen dinamik sayfalar
- **Responsive Tasarım**: Mobil uyumlu arayüz
- **Modern UI/UX**: Temiz ve sezgisel tasarım
- **Statik Varlıklar**: Optimize edilmiş CSS ve görseller

### 👤 Kullanıcı Özellikleri
- **Kimlik Doğrulama**: Giriş, kayıt, çıkış işlevselliği
- **Profil Yönetimi**: Kullanıcı bilgilerini güncelleme
- **Güvenli Oturumlar**: Cookie tabanlı kimlik doğrulama

### 📝 Çalışma Yönetimi
- **Dashboard**: Tüm çalışma materyallerinin genel görünümü
- **Notlar**: Çalışma notları oluşturma, düzenleme, görüntüleme ve organize etme
- **Konular**: Notları derslere/konulara göre kategorize etme
- **Arama**: Notları ve konuları hızlıca bulma

### 🤖 Yapay Zeka Entegrasyonu
- **AI Asistanı**: Google Gemini AI ile etkileşim
- **İçerik Üretimi**: AI destekli çalışma materyali oluşturma
- **Özetleme**: Uzun metinlerin özetlerini alma
- **Akıllı Öneriler**: Kişiselleştirilmiş öğrenme önerileri

### 📊 İçerik Görüntüleme
- **Markdown Desteği**: Markdown formatında notları görüntüleme
- **Zengin İçerik Görüntüleme**: Formatlanmış metin ve kod desteği
- **Görsel İşleme**: Çalışma görsellerini görüntüleme ve yönetme

---

## 🛠️ Teknolojiler

| Kategori | Teknoloji |
|----------|-----------|
| **Runtime** | Node.js 18+ |
| **Dil** | TypeScript 5.8+ |
| **Framework** | Express.js 5.x |
| **Şablon Motoru** | EJS 3.x |
| **Veritabanı** | MySQL 8.0+ |
| **ORM** | Sequelize 6.x |
| **HTTP İstemcisi** | Axios |
| **Markdown** | Marked |
| **Stil** | CSS3 |

---

## 🚀 Kurulum

### Gereksinimler
- Node.js 18 veya üstü
- MySQL 8.0 veya üstü
- Çalışan [Learnity API](../learnity-api) örneği
- npm veya yarn paket yöneticisi

### Adımlar

1. **Depoyu klonlayın**
   ```bash
   git clone https://github.com/yourusername/learnity.git
   cd learnity/learnity-app
   ```

2. **Bağımlılıkları yükleyin**
   ```bash
   npm install
   # veya
   yarn install
   ```

3. **Ortam değişkenlerini ayarlayın**
   ```bash
   cp .env.example .env
   # .env dosyasını düzenleyin
   ```

4. **Uygulamayı derleyin ve başlatın**
   ```bash
   npm run build
   npm start
   ```

5. **Geliştirme sunucusunu başlatın**
   ```bash
   npm run dev
   ```

---

## 🔐 Ortam Değişkenleri

Kök dizinde aşağıdaki değişkenlerle bir `.env` dosyası oluşturun:

```env
# Sunucu Yapılandırması
PORT=3001
NODE_ENV=development

# Veritabanı Yapılandırması (isteğe bağlı, yerel özellikler için)
DB_HOST=localhost
DB_PORT=3306
DB_NAME=learnity_app_db
DB_USER=root
DB_PASSWORD=your_password

# API Yapılandırması
API_BASE_URL=http://localhost:3000/api
API_TIMEOUT=30000

# Oturum Yapılandırması
SESSION_SECRET=your_session_secret_key
COOKIE_MAX_AGE=86400000

# Diğer Ayarlar
LOG_LEVEL=info
```

---

## 📁 Proje Yapısı

```
learnity-app/
├── app.ts                  # Uygulama giriş noktası
├── client/                 # İstemci tarafı kod
│   ├── controller/        # Rota controller'ları
│   │   ├── homeController.ts
│   │   ├── authController.ts
│   │   ├── noteController.ts
│   │   └── ...
│   ├── public/            # Statik varlıklar
│   │   ├── css/          # Stil sayfaları
│   │   │   ├── style.css
│   │   │   └── ...
│   │   └── img/          # Görseller ve ikonlar
│   │       ├── logo.png
│   │       └── ...
│   ├── services/          # İstemci tarafı servisler
│   │   └── apiService.ts  # API iletişimi
│   ├── views/             # EJS şablonları
│   │   ├── layouts/      # Layout şablonları
│   │   ├── partials/     # Yeniden kullanılabilir bileşenler
│   │   ├── home/          # Ana sayfa görünümleri
│   │   ├── auth/          # Kimlik doğrulama görünümleri
│   │   ├── notes/         # Not görünümleri
│   │   └── ...
│   └── index.ts           # İstemci rota toplayıcı
├── config/                 # Yapılandırma dosyaları
│   └── index.ts          # Ortam yapılandırması
├── data/                   # Veritabanı bağlantısı
│   └── db.ts             # Sequelize başlatma
├── middlewares/            # Express middleware'leri
│   ├── auth.ts           # Kimlik doğrulama middleware'i
│   └── ...
├── models/                 # Sequelize modelleri
│   ├── index.ts          # Model dışa aktarımları
│   └── ...
├── services/               # İş mantığı servisleri
│   ├── logger.ts         # Loglama servisi
│   └── ...
├── types/                  # TypeScript tip tanımları
│   ├── globalTypes.ts    # Global tip bildirimleri
│   └── ...
├── .env                    # Ortam değişkenleri (git'te yok)
├── .env.example            # Örnek ortam dosyası
├── .gitignore              # Git ignore kuralları
├── package.json            # Bağımlılıklar ve script'ler
├── tsconfig.json           # TypeScript yapılandırması
└── README.md               # Bu dosya
```

---

## 🏗️ İstemci Mimarisi

### Görünüm Katmanı (EJS Şablonları)
- **Layouts**: Temel sayfa yapısı (`layouts/main.ejs`)
- **Partials**: Yeniden kullanılabilir bileşenler (header, footer, navigation)
- **Pages**: Her rota için özel görünüm şablonları

### Controller Katmanı
- **HomeController**: Ana sayfa, dashboard
- **AuthController**: Giriş, kayıt, çıkış işleme
- **NoteController**: Not CRUD işlemleri
- **SubjectController**: Konu yönetimi
- **GeminiController**: AI etkileşim sayfaları

### Servis Katmanı
- **ApiService**: API iletişimi için HTTP istemcisi
- **AuthService**: Oturum ve kimlik doğrulama işleme
- **Logger**: Uygulama loglama

---

## 🔌 API Entegrasyonu

Uygulama, Axios kullanarak Learnity API ile iletişim kurar:

```typescript
// Örnek API çağrısı
import axios from 'axios';

const api = axios.create({
    baseURL: process.env.API_BASE_URL,
    timeout: 30000,
    withCredentials: true
});

// Notları getir
const getNotes = async () => {
    const response = await api.get('/notes');
    return response.data;
};
```

### Kimlik Doğrulama Akışı
1. Kullanıcı kimlik bilgilerini gönderir → App API'ye gönderir
2. API JWT token döndürür → App cookie'de saklar
3. Sonraki istekler token içerir → API doğrular
4. Token yenileme otomatik olarak işlenir

---

## 📱 Mevcut Rotalar

| Rota | Açıklama | Kimlik Doğrulama |
|-------|-------------|----------------|
| `/` | Ana/Landing sayfası | Hayır |
| `/login` | Giriş sayfası | Hayır |
| `/register` | Kayıt sayfası | Hayır |
| `/dashboard` | Kullanıcı dashboard'u | Evet |
| `/notes` | Tüm notları listele | Evet |
| `/notes/new` | Yeni not oluştur | Evet |
| `/notes/:id` | Not detaylarını görüntüle | Evet |
| `/notes/:id/edit` | Notu düzenle | Evet |
| `/subjects` | Tüm konuları listele | Evet |
| `/subjects/:id` | Konu detaylarını görüntüle | Evet |
| `/ai-assistant` | AI etkileşim sayfası | Evet |
| `/profile` | Kullanıcı profili | Evet |

---

## 🤝 İlgili Projeler

- **[Learnity API](../learnity-api)** - Bu uygulamayı güçlendiren backend API

---

## 📄 Lisans

Bu proje ISC Lisansı altında lisanslanmıştır - detaylar için [LICENSE](LICENSE) dosyasına bakın.

---

## 👨‍💻 Geliştirici

Daha iyi öğrenme deneyimleri için ❤️ ile geliştirildi.

---

<p align="center">
  <sub>☕ ve 💻 ile yapıldı</sub>
</p>
