# Redis URL Shortener & Analytics API

Sebuah proyek backend berbasis Go dan Redis untuk memendekkan URL (URL Shortener) dilengkapi dengan fitur Rate Limiter dan analytics pengunjung yang mendalam.

Proyek ini dirancang menggunakan **Clean Architecture** (Router -> Handler -> Service -> Repository) agar mudah dirawat dan dikembangkan.

## Fitur Utama
1. **URL Shortening**: Memendekkan URL panjang dengan alias acak atau custom alias yang diinginkan pengguna.
2. **TTL / Expiry**: Mengatur waktu kedaluwarsa URL (dalam detik) sehingga URL otomatis terhapus dari Redis setelah waktu habis.
3. **Redirect & Tracker**: Mengalihkan short link ke URL asli dan mencatat analitik kunjungan (IP Address, Referrer, & Waktu Akses) secara asinkron.
4. **IP-Based Rate Limiting**: Membatasi pembuatan short link per menit menggunakan Redis (Pencegahan spamming `/shorten`).
5. **Analytics Dashboard Data**: Menyediakan statistik total klik dan rincian 20 kunjungan terakhir.

---

## Spesifikasi Teknologi
- **Bahasa**: Go (Golang) 1.21+
- **Database / Cache**: Redis (menggunakan `go-redis/v9`)
- **Konfigurasi**: `.env` (menggunakan `godotenv`)

---

## Struktur Folder Proyek
```text
Tugas2_Redis/
├── cmd/
│   └── server/
│       └── main.go           # Entry point aplikasi
├── internal/
│   ├── config/
│   │   └── config.go         # Konfigurasi aplikasi & env loader
│   ├── handlers/
│   │   ├── health_handler.go # Endpoint healthcheck status server & Redis
│   │   └── url_handler.go    # HTTP Handlers untuk URL actions
│   ├── middleware/
│   │   ├── logger.go         # HTTP request logging middleware
│   │   ├── rate_limiter.go   # IP-based rate limiting middleware dengan Redis
│   │   └── request_id.go     # X-Request-ID generator middleware
│   ├── models/
│   │   └── url.go            # Struct models request/response data
│   ├── repository/
│   │   └── url_repository.go # Redis DB query operations
│   └── services/
│       └── url_service.go    # Validasi & Logika bisnis URL
├── pkg/
│   └── redis/
│       └── client.go         # Redis Client connection setup
├── routes/
│   └── routes.go             # Router mapping
├── .env.example              # File template environment variables
├── .env                      # File environment variables aktif
├── go.mod                    # Dependency definitions Go
├── Makefile                  # Perintah shortcut untuk mempermudah menjalankan proyek
└── README.md                 # Dokumentasi proyek
```

---

## Cara Menjalankan Proyek

### Prerequisites
1. **Go Compiler**: Pastikan Go terpasang di komputer Anda. [Download Go](https://go.dev/dl/).
2. **Redis Server**: Redis harus terpasang dan berjalan di local port `6379`. Anda dapat menjalankan Redis menggunakan Docker:
   ```bash
   docker run -d --name redis-local -p 6379:6379 redis:alpine
   ```

### Langkah Setup

1. **Clone / Buka Proyek**:
   Buka direktori proyek ini di VS Code atau terminal Anda.

2. **Salin File Konfigurasi**:
   Salin `.env.example` menjadi `.env` dan sesuaikan nilainya jika diperlukan.
   ```bash
   cp .env.example .env
   ```

3. **Unduh Dependencies**:
   Unduh semua library yang diperlukan:
   ```bash
   go mod tidy
   ```

4. **Jalankan Server**:
   Gunakan perintah `make` atau perintah `go run` langsung:
   ```bash
   make run
   # Atau
   go run cmd/server/main.go
   ```

---

## Dokumentasi API (Endpoints)

### 1. Health Check
Memeriksa status koneksi server ke Redis.
- **Method**: `GET`
- **URL**: `http://localhost:8080/health`
- **Response**:
  ```json
  {
    "checks": {
      "redis": "UP"
    },
    "status": "UP",
    "timestamp": "2026-07-17T21:35:00+07:00"
  }
  ```

### 2. Shorten URL
Membuat short URL baru. Dilengkapi dengan Rate Limit per IP.
- **Method**: `POST`
- **URL**: `http://localhost:8080/shorten`
- **Headers**: `Content-Type: application/json`
- **Request Body (Dengan Custom Alias & TTL 1 jam)**:
  ```json
  {
    "url": "https://github.com/redis/go-redis",
    "custom_alias": "go-redis-lib",
    "ttl_seconds": 3600
  }
  ```
- **Request Body (Default Acak & Tanpa Expiry)**:
  ```json
  {
    "url": "https://google.com"
  }
  ```
- **Response (201 Created)**:
  ```json
  {
    "short_url": "http://localhost:8080/go-redis-lib",
    "original_url": "https://github.com/redis/go-redis",
    "code": "go-redis-lib",
    "expires_at": "2026-07-17T22:35:00+07:00"
  }
  ```

### 3. Redirect / Kunjungan URL
Mengakses link pendek yang telah dibuat. Server akan mengalihkan pengguna ke URL tujuan asli (status code `307 Temporary Redirect`) dan mencatat data statistik secara asinkron.
- **Method**: `GET`
- **URL**: `http://localhost:8080/{code}` (Contoh: `http://localhost:8080/go-redis-lib`)

### 4. URL Analytics / Stats
Melihat statistik klik dan daftar 20 pengunjung terakhir untuk URL tertentu.
- **Method**: `GET`
- **URL**: `http://localhost:8080/{code}/stats` (Contoh: `http://localhost:8080/go-redis-lib/stats`)
- **Response**:
  ```json
  {
    "code": "go-redis-lib",
    "original_url": "https://github.com/redis/go-redis",
    "clicks": 5,
    "last_clicks": [
      {
        "timestamp": "2026-07-17T21:40:02+07:00",
        "ip": "127.0.0.1",
        "referrer": "Direct"
      },
      {
        "timestamp": "2026-07-17T21:38:15+07:00",
        "ip": "192.168.1.5",
        "referrer": "https://t.co/some-link"
      }
    ]
  }
  ```
