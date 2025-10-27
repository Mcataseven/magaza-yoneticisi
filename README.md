# Mağaza Yöneticisi Web Paneli

## Proje Hakkında
Mağaza Yöneticisi, ürün, envanter, sipariş ve müşteri yönetimini kolaylaştıran bir web panelidir. Bu proje, kullanıcıların mağaza işlemlerini etkili bir şekilde yönetmelerine olanak tanır.

## Teknoloji Yığını
- Laravel 11
- Nuxt 3
- Vue 3
- MySQL
- TailwindCSS
- Docker

## Özellikler
- Ürün yönetimi
- Envanter takibi
- Sipariş yönetimi
- Müşteri yönetimi
- Ödeme takibi
- Rol tabanlı erişim kontrolü
- KPI'lar ile gösterge paneli
- Raporlama
- Denetim günlükleri

## Kurulum Talimatları
### Docker ile Kurulum
```bash
# Docker ile başlatma
docker-compose up -d

# Container'lara erişim
docker exec -it magaza_yoneticisi_app bash
```

### Manuel Kurulum
1. Projeyi klonlayın:
   ```bash
   git clone https://github.com/Mcataseven/magaza-yoneticisi.git
   cd magaza-yoneticisi
   ```
2. Gerekli bağımlılıkları yükleyin:
   ```bash
   composer install
   npm install
   ```
3. Ortam dosyasını oluşturun:
   ```bash
   cp .env.example .env
   ```
4. Veritabanını yapılandırın ve migrasyonları çalıştırın:
   ```bash
   php artisan migrate
   ```

## Demo Verileri
- **Sahibi:** owner@demo.local / Şifre: 123456
- **Yönetici:** manager@demo.local / Şifre: 123456
- **Satış:** sales@demo.local / Şifre: 123456

## API Uç Noktaları
- GET /api/products - Ürün listesini al
- POST /api/products - Yeni ürün ekle
- GET /api/orders - Sipariş listesini al
- POST /api/orders - Yeni sipariş oluştur

## Proje Yapısı
```
magaza-yoneticisi/
├── app/
├── config/
├── database/
├── public/
├── resources/
├── routes/
└── tests/
```

## Ekran Görüntüleri
![Ekran Görüntüsü](link_to_placeholder_image)

## Lisans
MIT