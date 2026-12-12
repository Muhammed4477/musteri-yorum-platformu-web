# MüşteriYorum Platformu

![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-4.x-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14%2B-4169E1?logo=postgresql&logoColor=white)
![Sequelize](https://img.shields.io/badge/Sequelize-ORM-52B0E7?logo=sequelize&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)
![License](https://img.shields.io/badge/Lisans-MIT-slate)

**Türkçe müşteri yorumlarını yapay zeka destekli duygu analiziyle yöneten, çok rollü (Müşteri · İşletme Sahibi · Yönetici) tam yığın web platformu.**

> **Geliştirici:** Muhammed Çelik — İnternet Programcılığı & Yapay Zeka Dersi Projesi  
> **Ayrıntılı Mimari Doküman:** [`docs/MIMARI_DOKUMANI.md`](docs/MIMARI_DOKUMANI.md)

---

## Proje Hakkında

**MüşteriYorum**, müşterilerin işletmelere puan ve yorum bırakabildiği, işletme sahiplerinin gelen yorumları duygu analiziyle takip edip PDF/Excel raporlar alabildiği ve yöneticilerin tüm sistemi denetleyebildiği **üç katmanlı** bir web uygulamasıdır.

Sisteme yeni bir yorum eklendiğinde arka planda **Python FastAPI** servisi (`YZ_API_URL`) devreye girer; metin **TF-IDF + Lojistik Regresyon** modelinden geçerek `olumlu / olumsuz / nötr` duygu etiketiyle kaydedilir. Yapay zeka servisi kapalı olsa dahi yerleşik fallback mekanizması sayesinde platform kesintisiz çalışmaya devam eder.

```mermaid
flowchart LR
    U[Tarayıcı / Bootstrap 5 UI] -->|HTTP + JWT Bearer| API[Node.js & Express API]
    API -->|Sequelize ORM| DB[(PostgreSQL)]
    API -->|Asenkron HTTP| AI[Python FastAPI NLP Servisi]
    API -->|PDFKit & XLSX| RPT[PDF / Excel Rapor Çıktısı]
```

---

## Özellikler

### Müşteri (`musteri`)
- İşletmeleri ada, şehre, ilçeye ve kategoriye göre arama ve filtreleme
- Yıldız puanı ve metinle yorum bırakma
- Kendi yorumlarını görüntüleme ve silme
- Profil bilgilerini güncelleme ve hesap yönetimi

### İşletme Sahibi (`user`)
- Gelen yorumları duygu renk kodlamasıyla listeleme, filtreleme ve resmi yanıt yazma
- **CSV / Excel ile toplu yorum yükleme** (UTF-8 + BOM korumalı)
- Grafik tabanlı duygu dağılımı, aylık trend ve akıllı aksiyon önerileri
- **PDF** (`PDFKit`) ve **Excel** (`xlsx`) formatında rapor dışa aktarma

### Yönetici (`admin`)
- Sistem genelindeki kullanıcı, işletme ve yorumları tek panelden yönetme
- Platform geneli özet istatistiklerini izleme

### Güvenlik ve Yetkilendirme
- **JWT (`jsonwebtoken`)** + **rol tabanlı erişim kontrolü** (`ara_yazilim/kimlik.js`, `ara_yazilim/rol.js`)
- **bcryptjs** ile tuzlanmış şifre özetleme
- Hassas yapılandırmalar tamamen ortam değişkenleri (`.env`) üzerinden yönetilir

---

## Teknoloji Yığını

| Katman | Teknoloji |
| :--- | :--- |
| **Sunucu** | Node.js (≥ 20), Express.js |
| **Veritabanı** | PostgreSQL (≥ 14), Sequelize ORM |
| **Kimlik Doğrulama** | JWT (`jsonwebtoken`), `bcryptjs`, `express-validator` |
| **Dosya & Raporlama** | `multer`, `xlsx`, `pdfkit` |
| **Yapay Zeka (Opsiyonel)** | Python, FastAPI, scikit-learn (TF-IDF + Logistic Regression) |
| **Arayüz** | HTML5, CSS3, Bootstrap 5, Chart.js, Vanilla ES6+ JS |
| **Dağıtım** | Render (`render.yaml`) |

---

## Kurulum ve Çalıştırma

### Gereksinimler

| Araç | Önerilen Sürüm |
| :--- | :--- |
| Node.js | ≥ 20 |
| PostgreSQL | ≥ 14 |
| Python *(opsiyonel YZ servisi için)* | ≥ 3.10 |

### 1. Depoyu Klonlayın ve Bağımlılıkları Kurun

```bash
git clone https://github.com/Muhammed4477/musteri-yorum-platformu-web.git
cd musteri-yorum-platformu-web
npm install
```

### 2. Ortam Değişkenlerini Hazırlayın

`.env.example` dosyasını kopyalayarak kendi `.env` dosyanızı oluşturun (`.env` dosyası `.gitignore` içindedir ve kesinlikle commit edilmemelidir):

```bash
cp .env.example .env
```

`.env` dosyasındaki PostgreSQL ve `JWT_SECRET` değerlerini kendi ortamınıza göre doldurun:

```env
PORT=3000
DB_HOST=localhost
DB_PORT=5432
DB_NAME=musteri_yorum
DB_USER=kullanici_adiniz
DB_PASS=sifreniz
JWT_SECRET=guclu_rastgele_bir_anahtar_buraya
JWT_EXPIRE=7d
YZ_API_URL=http://localhost:8000/api/analyze
```

### 3. Veritabanını Oluşturun ve Sunucuyu Başlatın

```sql
CREATE DATABASE musteri_yorum;
```

```bash
# Üretim modu
npm start

# Geliştirme modu (nodemon)
npm run dev
```

İlk çalıştırmada Sequelize tüm tabloları, 5 temel kategoriyi ve varsayılan kayıtları otomatik oluşturur. Uygulama `http://localhost:3000` adresinde açılır.

> **Not:** Yapay zeka servisi (`YZ_API_URL`) opsiyoneldir. Servis çalışmıyorken platform fallback analizle sorunsuz çalışmaya devam eder.

### 4. Render ile Bulut Dağıtımı

Repo kökündeki [`render.yaml`](render.yaml) dosyası ile Render üzerinde Web Service + PostgreSQL veritabanı tek adımda (Blueprint) dağıtılabilir. `JWT_SECRET` ve veritabanı bilgileri Render tarafından güvenli biçimde otomatik oluşturulur.

---

## Proje Yapısı

```text
musteri-yorum-platformu-web/
├── sunucu.js                  # Express giriş noktası ve veritabanı senkronizasyonu
├── package.json               # Proje bağımlılıkları ve scriptler
├── render.yaml                # Render Blueprint dağıtım yapılandırması
├── .env.example               # Ortam değişkenleri şablonu
├── ayarlar/
│   └── veritabani.js          # Sequelize PostgreSQL bağlantı ayarları
├── modeller/                  # Sequelize ORM modelleri
│   ├── Kullanici.js
│   ├── Isletme.js
│   ├── Yorum.js
│   ├── AnalizSonucu.js
│   ├── TopluYukleme.js
│   └── Kategori.js
├── ara_yazilim/
│   ├── kimlik.js              # JWT doğrulama ara yazılımı
│   └── rol.js                 # Rol tabanlı yetkilendirme ara yazılımı
├── rotalar/                   # REST API rotaları
│   ├── kimlik.js              # /api/auth
│   ├── isletmeler.js          # /api/businesses
│   ├── musteri.js             # /api/musteri
│   ├── yorumlar.js            # /api/reviews
│   ├── analiz.js              # /api/analysis
│   ├── raporlar.js            # /api/reports
│   └── yonetici.js            # /api/admin
├── arayuz/                    # Statik web arayüzü (HTML / CSS / JS)
│   ├── index.html             # Açılış sayfası
│   ├── giris.html             # Giriş / Kayıt
│   ├── musteri/               # Müşteri sayfaları
│   ├── panel/                 # İşletme sahibi kontrol paneli
│   ├── analiz/                # Duygu analizi ve aksiyon ekranı
│   ├── yorumlar/              # Yorum listesi, ekleme ve CSV yükleme
│   ├── raporlar/              # PDF / Excel rapor indirme ekranı
│   ├── yonetici/              # Yönetici paneli
│   ├── hakkinda/              # Hakkımızda sayfası
│   ├── gelistirici/           # Geliştirici künyesi
│   ├── iletisim/              # İletişim sayfası
│   ├── betikler/              # Ortak JS (ana.js, grafikler.js, altbilgi.js, il-ilce.js)
│   └── stiller/               # Ortak CSS (stil.css)
├── docs/
│   └── MIMARI_DOKUMANI.md     # Ayrıntılı mimari, veritabanı ve teknik doküman
├── varliklar/fonts/           # PDF raporlama için Türkçe karakter destekli yazı tipleri
└── uploads/                   # Geçici CSV/Excel yüklemeleri (.gitignore kapsamındadır)
```

---

## API Uç Noktaları

### Kimlik Doğrulama — `/api/auth`
| Yöntem | Uç Nokta | Açıklama | Yetki |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Yeni kullanıcı kaydı | Herkese açık |
| `POST` | `/api/auth/login` | Giriş yap ve JWT al | Herkese açık |
| `GET` | `/api/auth/me` | Aktif kullanıcı profili | JWT |
| `PUT` | `/api/auth/me` | Profil ve şifre güncelleme | JWT |
| `DELETE` | `/api/auth/me` | Hesabı kalıcı olarak sil | JWT |

### İşletmeler & Müşteri — `/api/businesses` · `/api/musteri`
| Yöntem | Uç Nokta | Açıklama | Yetki |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/businesses` | İşletmeleri listele ve filtrele | Herkese açık |
| `GET` | `/api/businesses/:id` | İşletme detayı ve yorumları | Herkese açık |
| `POST` | `/api/musteri/yorum` | Yeni müşteri yorumu ekle | `musteri` |
| `GET` | `/api/musteri/yorumlarim` | Kullanıcının kendi yorumları | `musteri` |
| `DELETE` | `/api/musteri/yorum/:id` | Kendi yorumunu sil | `musteri` |

### Yorum Yönetimi, Analiz & Raporlar — `/api/reviews` · `/api/analysis` · `/api/reports`
| Yöntem | Uç Nokta | Açıklama | Yetki |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/reviews` | İşletme yorumlarını listele | JWT |
| `POST` | `/api/reviews` | Manuel yorum ekle | JWT |
| `PUT` | `/api/reviews/:id/yanit` | Yoruma işletme yanıtı ekle | JWT |
| `POST` | `/api/reviews/upload` | CSV / Excel toplu yorum yükleme | JWT |
| `GET` | `/api/analysis/summary` | Duygu dağılımı ve analiz özeti | JWT |
| `GET` | `/api/analysis/aksiyonlar` | Öncelikli iyileştirme önerileri | JWT |
| `POST` | `/api/analysis/trigger` | Seçili yorumları yeniden analiz et | JWT |
| `GET` | `/api/reports/pdf` | PDF analiz raporu indir | JWT |
| `GET` | `/api/reports/excel` | Excel rapor dışa aktar | JWT |

### Yönetici — `/api/admin`
| Yöntem | Uç Nokta | Açıklama | Yetki |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/admin/stats` | Sistem geneli istatistikler | `admin` |
| `GET` | `/api/admin/users` | Tüm kullanıcıları listele | `admin` |
| `GET` | `/api/admin/businesses` | Tüm işletmeleri listele | `admin` |
| `GET` | `/api/admin/reviews` | Tüm yorumları listele | `admin` |

---

## Lisans

Bu proje [MIT Lisansı](LICENSE) altında lisanslanmıştır.
