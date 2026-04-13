# GoLearn — Uzaktan Eğitim Platformu API

> **Öğrenci:** PACOME BERINYUY FONDZENYUY  
> **Öğrenci No:** 24080410151

---

## 📖 Proje Hakkında

GoLearn, **Go**, **Gin**, **GORM** ve **SQLite** kullanılarak geliştirilmiş kapsamlı bir uzaktan eğitim platformu REST API'sidir. JWT tabanlı kimlik doğrulama, rol bazlı erişim kontrolü, quiz sistemi, ilerleme takibi ve gerçek zamanlı WebSocket iletişimi sunar.

---

## 🚀 Teknolojiler

| Teknoloji | Açıklama |
|-----------|---------|
| Go 1.22 | Ana programlama dili |
| Gin | HTTP web framework |
| GORM | ORM kütüphanesi |
| SQLite | Veritabanı (pure-Go driver) |
| JWT | Kimlik doğrulama |
| WebSocket (gorilla) | Gerçek zamanlı iletişim |
| Swagger (swaggo) | API dokümantasyonu |
| Docker | Konteynerizasyon |
| Rate Limiting | IP bazlı istek sınırlama |

---

## 📋 Proje Adımları (13/13)

| # | Adım | Durum |
|---|------|-------|
| 1 | Proje Kurulumu & İskelet Yapı | ✅ |
| 2 | Veritabanı & Modeller | ✅ |
| 3 | Authentication — Register, Login, JWT | ✅ |
| 4 | RBAC — Öğretmen vs Öğrenci | ✅ |
| 5 | Kurs CRUD + Sahiplik Kontrolü | ✅ |
| 6 | Ders Yönetimi — Nested Resource API | ✅ |
| 7 | Quiz Sistemi — Otomatik Puanlama | ✅ |
| 8 | İlerleme Takibi — Yüzde Hesaplama | ✅ |
| 9 | Pagination & Filtering | ✅ |
| 10 | Rate Limiting Middleware | ✅ |
| 11 | WebSocket — Canlı Sınıf | ✅ |
| 12 | Swagger API Dokümantasyonu | ✅ |
| 13 | Docker — Konteynerizasyon | ✅ |

---

## 🗂️ Proje Yapısı

```
golearn/
├── main.go                 # Uygulama giriş noktası, route tanımları
├── database/
│   └── db.go              # Veritabanı bağlantısı & AutoMigrate
├── models/
│   ├── user.go            # User modeli
│   ├── course.go          # Course modeli
│   ├── lesson.go          # Lesson modeli
│   ├── quiz.go            # Quiz, Question, QuizResult modelleri
│   └── progress.go        # Progress modeli
├── handlers/
│   ├── auth.go            # Register & Login handler
│   ├── course.go          # Kurs CRUD handler
│   ├── lesson.go          # Ders handler (nested resource)
│   ├── quiz.go            # Quiz & submit handler
│   ├── progress.go        # İlerleme takibi handler
│   └── websocket.go       # WebSocket canlı sınıf handler
├── middleware/
│   ├── auth.go            # JWT doğrulama & CORS middleware
│   ├── rbac.go            # Rol bazlı erişim kontrolü
│   └── ratelimit.go       # IP bazlı rate limiting
├── docs/                  # Swagger otomatik üretilen dosyalar
├── Dockerfile             # Multi-stage Docker build
├── docker-compose.yml     # Docker Compose yapılandırması
└── go.mod / go.sum        # Go modül dosyaları
```

---

## ⚙️ Çalıştırma

### Yerel Geliştirme

```bash
# Bağımlılıkları indir
go mod download

# Sunucuyu başlat
go run main.go

# veya derleyip çalıştır
go build -o golearn.exe .
./golearn.exe
```

Sunucu `http://localhost:8090` adresinde başlar.

### Docker ile Çalıştırma

```bash
docker compose up --build -d
```

---

## 📡 API Endpoint'leri

### Auth (Herkese Açık)
| Method | Endpoint | Açıklama |
|--------|----------|---------|
| POST | `/api/auth/register` | Kullanıcı kaydı |
| POST | `/api/auth/login` | Giriş & JWT token |

### Kurslar (JWT Gerekli)
| Method | Endpoint | Açıklama |
|--------|----------|---------|
| GET | `/api/courses` | Tüm kurslar (sayfalama + filtre) |
| GET | `/api/courses/:id` | Kurs detayı |
| POST | `/api/courses` | Kurs oluştur (öğretmen) |
| PUT | `/api/courses/:id` | Kurs güncelle (sahibi) |
| DELETE | `/api/courses/:id` | Kurs sil (sahibi) |

### Dersler
| Method | Endpoint | Açıklama |
|--------|----------|---------|
| GET | `/api/courses/:id/lessons` | Kursun dersleri |
| POST | `/api/courses/:id/lessons` | Ders ekle (öğretmen) |

### Quiz
| Method | Endpoint | Açıklama |
|--------|----------|---------|
| GET | `/api/lessons/:id/quiz` | Quiz getir |
| POST | `/api/lessons/:id/quiz` | Quiz oluştur (öğretmen) |
| POST | `/api/quiz/:id/submit` | Quiz çöz & puan al |

### İlerleme
| Method | Endpoint | Açıklama |
|--------|----------|---------|
| POST | `/api/lessons/:id/complete` | Dersi tamamla |
| GET | `/api/my/progress` | İlerleme görüntüle |

### WebSocket
| Method | Endpoint | Açıklama |
|--------|----------|---------|
| WS | `/ws/classroom/:courseId` | Canlı sınıf bağlantısı |

### Dokümantasyon
| Method | Endpoint | Açıklama |
|--------|----------|---------|
| GET | `/swagger/index.html` | Swagger UI |

---

## 🔐 Kimlik Doğrulama

Tüm korumalı endpoint'ler için HTTP header'ına JWT token ekleyin:

```
Authorization: Bearer <token>
```

---

## 🧪 Örnek Test

```bash
# 1. Öğretmen kaydı
curl -X POST http://localhost:8090/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Ahmet Hoca","email":"ahmet@test.com","password":"123456","role":"teacher"}'

# 2. Token ile kurs oluştur
curl -X POST http://localhost:8090/api/courses \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"title":"Go ile Web Gelistirme","category":"go"}'
```

---

## 📄 Lisans

Bu proje akademik amaçlı geliştirilmiştir.
