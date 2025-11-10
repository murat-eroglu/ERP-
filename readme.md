# ERP System - Project Description / ERP Sistemi - Proje Açıklaması

---

## English / İngilizce

### Overview / Genel Bakış

This is a **Modern Enterprise Resource Planning (ERP) System** built with cutting-edge technologies. The system integrates core ERP functionalities (product management, order processing, inventory control, pricing) with IKOS case management (contracts, service requests, status tracking) in a unified platform.

Bu, modern teknolojilerle geliştirilmiş **Modern Kurumsal Kaynak Planlama (ERP) Sistemi**dir. Sistem, temel ERP işlevlerini (ürün yönetimi, sipariş işleme, stok kontrolü, fiyatlandırma) IKOS durum yönetimi (sözleşmeler, servis talepleri, durum takibi) ile tek bir platformda birleştirir.

---

### Key Features / Temel Özellikler

#### ERP Core Modules / ERP Çekirdek Modülleri

- **Product Management / Ürün Yönetimi**
  - Product catalog with SKU management
  - Category organization
  - Price and cost tracking
  - Product status management (Active, Inactive, Discontinued)
  
  - Ürün kataloğu ve SKU yönetimi
  - Kategori organizasyonu
  - Fiyat ve maliyet takibi
  - Ürün durum yönetimi (Aktif, Pasif, Üretimden Kaldırıldı)

- **Order Management / Sipariş Yönetimi**
  - Complete order lifecycle management
  - Automatic inventory reservation
  - Order status tracking (Pending, Confirmed, Processing, Shipped, Delivered, Cancelled, Returned)
  - Multi-item order support
  - Customer information management
  
  - Tam sipariş yaşam döngüsü yönetimi
  - Otomatik stok rezervasyonu
  - Sipariş durum takibi (Beklemede, Onaylandı, İşleniyor, Gönderildi, Teslim Edildi, İptal Edildi, İade Edildi)
  - Çoklu ürün sipariş desteği
  - Müşteri bilgi yönetimi

- **Inventory Management / Stok Yönetimi**
  - Real-time inventory tracking
  - Stock movements and history
  - Inventory reservations for orders
  - Low stock alerts
  - Reorder level management
  - Warehouse location tracking
  
  - Gerçek zamanlı stok takibi
  - Stok hareketleri ve geçmişi
  - Siparişler için stok rezervasyonları
  - Düşük stok uyarıları
  - Yeniden sipariş seviyesi yönetimi
  - Depo konumu takibi

- **Pricing Management / Fiyatlandırma Yönetimi**
  - Dynamic pricing rules
  - Multiple discount types (Percentage, Fixed Amount)
  - Volume-based pricing
  - Customer-specific pricing
  - Category-based pricing
  - Promotional campaigns
  - Priority-based rule application
  
  - Dinamik fiyat kuralları
  - Çoklu indirim tipleri (Yüzde, Sabit Tutar)
  - Miktar bazlı fiyatlandırma
  - Müşteri özel fiyatlandırma
  - Kategori bazlı fiyatlandırma
  - Promosyon kampanyaları
  - Öncelik bazlı kural uygulaması

#### IKOS Case Management / IKOS Durum Yönetimi

- **Case Management / Durum Yönetimi**
  - Customer case tracking
  - Multiple case types (Contract, Service Request, Complaint, Inquiry, Technical Issue, Billing)
  - Priority management (Low, Medium, High, Urgent)
  - Status workflow (Open, In Progress, Waiting Customer, Resolved, Closed, Cancelled)
  - Activity logging
  - Case attachments support
  
  - Müşteri durum takibi
  - Çoklu durum tipleri (Sözleşme, Servis Talebi, Şikayet, Soru, Teknik Sorun, Fatura)
  - Öncelik yönetimi (Düşük, Orta, Yüksek, Acil)
  - Durum iş akışı (Açık, İşlemde, Müşteri Bekleniyor, Çözümlendi, Kapatıldı, İptal Edildi)
  - Aktivite kayıtları
  - Durum eklentileri desteği

- **Contract Management / Sözleşme Yönetimi**
  - Service contract management
  - Contract types (Service, Maintenance, Support, Custom)
  - Automatic renewal tracking
  - Contract status management (Draft, Active, Expired, Terminated, Renewed)
  - Terms and conditions management
  - Pricing rules per contract
  
  - Servis sözleşme yönetimi
  - Sözleşme tipleri (Hizmet, Bakım, Destek, Özel)
  - Otomatik yenileme takibi
  - Sözleşme durum yönetimi (Taslak, Aktif, Süresi Dolmuş, Feshedilmiş, Yenilendi)
  - Şartlar ve koşullar yönetimi
  - Sözleşme bazlı fiyatlandırma kuralları

- **Service Request Management / Servis Talep Yönetimi**
  - Service request tracking
  - Request types (Installation, Repair, Maintenance, Inspection, Consultation, Emergency)
  - Scheduling and assignment
  - Status tracking (Pending, Scheduled, In Progress, Completed, Cancelled, Deferred)
  - Integration with cases and contracts
  
  - Servis talep takibi
  - Talep tipleri (Kurulum, Onarım, Bakım, Muayene, Danışmanlık, Acil)
  - Planlama ve atama
  - Durum takibi (Beklemede, Planlandı, İşlemde, Tamamlandı, İptal Edildi, Ertelendi)
  - Durumlar ve sözleşmelerle entegrasyon

#### Integration & Synchronization / Entegrasyon ve Senkronizasyon

- **ERP-IKOS Synchronization / ERP-IKOS Senkronizasyonu**
  - Automatic data synchronization between ERP and IKOS modules
  - Sync log tracking
  - Error handling and retry mechanisms
  - Background job processing
  
  - ERP ve IKOS modülleri arasında otomatik veri senkronizasyonu
  - Senkronizasyon log takibi
  - Hata yönetimi ve yeniden deneme mekanizmaları
  - Arka plan iş işleme

---

### Technology Stack / Teknoloji Yığını

#### Backend / Arka Uç

- **Runtime**: Node.js (v18+)
- **Language**: TypeScript (strict mode)
- **Framework**: Express.js
- **Database**: PostgreSQL (v14+)
- **ORM**: Prisma
- **Caching & Queues**: Redis (v6+)
- **Job Queue**: Bull (Redis-based)
- **Authentication**: JWT (JSON Web Tokens)
- **Security**: Helmet.js, Express Rate Limit
- **Validation**: Express Validator
- **Logging**: Winston
- **Testing**: Jest

#### Frontend / Ön Uç

- **Framework**: React (v18+)
- **Build Tool**: Vite (v5+)
- **HTTP Client**: Axios
- **Routing**: React Router DOM (v6+)
- **Styling**: CSS3

#### Infrastructure / Altyapı

- **Containerization**: Docker & Docker Compose
- **Database**: PostgreSQL
- **Cache/Queue**: Redis
- **Deployment**: Azure App Service (ready)
- **CI/CD**: GitHub Actions (ready)

---

### Architecture / Mimari

#### Multi-Tenant Support / Çoklu Kiracı Desteği

The system supports multi-tenant architecture, allowing multiple organizations to use the same instance with complete data isolation:

Sistem, çoklu kiracı mimarisini destekler ve birden fazla organizasyonun aynı örnekte tam veri izolasyonu ile kullanmasına olanak tanır:

- **Tenant Isolation**: Each tenant has isolated data
- **Tenant Management**: Tenant creation, activation, and settings
- **Subdomain Support**: Optional subdomain routing per tenant
- **Plan Management**: Different subscription plans (FREE, BASIC, PRO, ENTERPRISE)

- **Kiracı İzolasyonu**: Her kiracının izole verisi vardır
- **Kiracı Yönetimi**: Kiracı oluşturma, aktivasyon ve ayarları
- **Alt Alan Adı Desteği**: Kiracı başına opsiyonel alt alan adı yönlendirmesi
- **Plan Yönetimi**: Farklı abonelik planları (ÜCRETSİZ, TEMEL, PRO, KURUMSAL)

#### Authentication & Authorization / Kimlik Doğrulama ve Yetkilendirme

- **User Management**: User accounts with email and username
- **Role-Based Access Control (RBAC)**: System and tenant-specific roles
- **Permission System**: Granular permissions per module
- **JWT Authentication**: Secure token-based authentication
- **Session Management**: Last login tracking

- **Kullanıcı Yönetimi**: E-posta ve kullanıcı adı ile kullanıcı hesapları
- **Rol Tabanlı Erişim Kontrolü (RBAC)**: Sistem ve kiracı özel rolleri
- **İzin Sistemi**: Modül başına detaylı izinler
- **JWT Kimlik Doğrulama**: Güvenli token tabanlı kimlik doğrulama
- **Oturum Yönetimi**: Son giriş takibi

#### Background Workers / Arka Plan İşçileri

The system uses Bull queues for asynchronous processing:

Sistem, asenkron işleme için Bull kuyruklarını kullanır:

- **Order Worker**: Processes orders, manages inventory reservations, handles cancellations
- **Inventory Worker**: Syncs inventory, checks low stock levels, generates reorder suggestions
- **Sync Worker**: Handles ERP-IKOS synchronization, data transformation, error recovery
- **Case Worker**: Processes cases, syncs with ERP, sends notifications

- **Sipariş İşçisi**: Siparişleri işler, stok rezervasyonlarını yönetir, iptalleri ele alır
- **Stok İşçisi**: Stoku senkronize eder, düşük stok seviyelerini kontrol eder, yeniden sipariş önerileri oluşturur
- **Senkronizasyon İşçisi**: ERP-IKOS senkronizasyonunu yönetir, veri dönüştürme, hata kurtarma
- **Durum İşçisi**: Durumları işler, ERP ile senkronize eder, bildirimler gönderir

---

### Project Structure / Proje Yapısı

```
erp/
├── src/
│   ├── config/              # Configuration files
│   │   ├── database.ts      # Database connection
│   │   ├── redis.ts         # Redis connection
│   │   ├── queue.ts         # Bull queue setup
│   │   └── tenantContext.ts # Multi-tenant context
│   │
│   ├── middleware/          # Express middleware
│   │   ├── auth.ts          # Authentication middleware
│   │   ├── errorHandler.ts  # Error handling
│   │   ├── rateLimiter.ts   # Rate limiting
│   │   └── validator.ts     # Input validation
│   │
│   ├── modules/             # Feature modules
│   │   ├── auth/            # Authentication & authorization
│   │   ├── products/        # Product management
│   │   ├── pricing/         # Pricing management
│   │   ├── orders/          # Order management
│   │   ├── inventory/       # Inventory management
│   │   ├── ikos/            # IKOS modules
│   │   │   ├── case/        # Case management
│   │   │   ├── contract/    # Contract management
│   │   │   └── serviceRequest/ # Service requests
│   │   └── sync/            # ERP-IKOS synchronization
│   │
│   ├── workers/             # Background workers
│   │   ├── orderWorker.ts   # Order processing
│   │   ├── inventoryWorker.ts # Inventory sync
│   │   ├── syncWorker.ts   # Sync processing
│   │   └── caseWorker.ts   # Case processing
│   │
│   ├── utils/               # Utility functions
│   │   ├── logger.ts        # Winston logger
│   │   └── ...
│   │
│   └── server.ts            # Express server entry point
│
├── frontend/
│   ├── src/
│   │   ├── components/      # React components
│   │   │   ├── Login.jsx    # Login component
│   │   │   ├── Products.jsx # Product management UI
│   │   │   ├── Orders.jsx   # Order management UI
│   │   │   ├── Inventory.jsx # Inventory management UI
│   │   │   ├── Pricing.jsx  # Pricing management UI
│   │   │   ├── Cases.jsx    # Case management UI
│   │   │   ├── Contracts.jsx # Contract management UI
│   │   │   ├── ServiceRequests.jsx # Service request UI
│   │   │   └── AyarModal.jsx # Settings modal
│   │   │
│   │   ├── contexts/        # React contexts
│   │   │   └── AuthContext.jsx # Authentication context
│   │   │
│   │   ├── utils/           # Utility functions
│   │   │   └── api.js       # API configuration
│   │   │
│   │   ├── App.jsx          # Main application component
│   │   └── main.jsx         # Application entry point
│   │
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
│
├── prisma/
│   ├── schema.prisma        # Database schema
│   └── migrations/          # Database migrations
│
├── scripts/                 # Utility scripts
│   ├── seed.ts              # Database seeding
│   ├── auth-seed.ts         # Auth data seeding
│   └── multi-tenant-seed.ts # Multi-tenant seeding
│
├── docker-compose.yml       # Docker Compose configuration
├── package.json
├── tsconfig.json
└── README.md
```

---

### Database Schema / Veritabanı Şeması

#### Core Models / Çekirdek Modeller

**Tenant Model**
- Multi-tenant organization management
- Subdomain and slug support
- Plan management
- Settings storage

**User Model**
- User authentication
- Tenant association
- Role assignment
- Profile information

**Role Model**
- System and tenant-specific roles
- Permission management
- Role-based access control

**Product Model**
- Product catalog
- SKU management (unique per tenant)
- Pricing information
- Status tracking

**Inventory Model**
- Stock levels
- Reserved quantities
- Reorder levels
- Warehouse locations

**Order Model**
- Order lifecycle
- Customer information
- Status tracking
- Financial calculations

**PriceRule Model**
- Dynamic pricing rules
- Discount management
- Rule priorities
- Validity periods

#### IKOS Models / IKOS Modelleri

**Case Model**
- Customer case tracking
- Type and priority management
- Status workflow
- Integration with orders and contracts

**Contract Model**
- Service contract management
- Automatic renewal
- Terms and conditions
- Status tracking

**ServiceRequest Model**
- Service request tracking
- Scheduling and assignment
- Status management
- Integration with cases and contracts

#### Integration Models / Entegrasyon Modelleri

**SyncLog Model**
- Synchronization tracking
- Error logging
- Retry management
- Status monitoring

---

### API Endpoints / API Uç Noktaları

#### Authentication / Kimlik Doğrulama

- `POST /api/v1/auth/login` - User login
- `POST /api/v1/auth/logout` - User logout
- `GET /api/v1/auth/me` - Get current user

#### Products / Ürünler

- `GET /api/v1/products` - List products (with pagination)
- `GET /api/v1/products/:id` - Get product by ID
- `GET /api/v1/products/sku/:sku` - Get product by SKU
- `POST /api/v1/products` - Create product
- `PUT /api/v1/products/:id` - Update product
- `DELETE /api/v1/products/:id` - Delete product

#### Orders / Siparişler

- `GET /api/v1/orders` - List orders (with pagination and filters)
- `GET /api/v1/orders/:id` - Get order by ID
- `GET /api/v1/orders/number/:orderNumber` - Get order by order number
- `POST /api/v1/orders` - Create order
- `PUT /api/v1/orders/:id/status` - Update order status

#### Inventory / Stok

- `GET /api/v1/inventory/:productId` - Get inventory by product
- `GET /api/v1/inventory/:productId/availability` - Check availability
- `POST /api/v1/inventory/:productId/add` - Add inventory (restock)
- `GET /api/v1/inventory/movements` - Get inventory movements

#### Pricing / Fiyatlandırma

- `POST /api/v1/pricing/calculate/:productId` - Calculate price
- `GET /api/v1/pricing/rules` - List price rules
- `POST /api/v1/pricing/rules` - Create price rule
- `PUT /api/v1/pricing/rules/:id` - Update price rule
- `DELETE /api/v1/pricing/rules/:id` - Delete price rule

#### IKOS - Cases / IKOS - Durumlar

- `GET /api/v1/ikos/cases` - List cases
- `GET /api/v1/ikos/cases/:id` - Get case by ID
- `POST /api/v1/ikos/cases` - Create case
- `PUT /api/v1/ikos/cases/:id` - Update case
- `PUT /api/v1/ikos/cases/:id/status` - Update case status
- `POST /api/v1/ikos/cases/:id/comments` - Add comment to case

#### IKOS - Contracts / IKOS - Sözleşmeler

- `GET /api/v1/ikos/contracts` - List contracts
- `GET /api/v1/ikos/contracts/:id` - Get contract by ID
- `POST /api/v1/ikos/contracts` - Create contract
- `PUT /api/v1/ikos/contracts/:id` - Update contract
- `PUT /api/v1/ikos/contracts/:id/activate` - Activate contract

#### IKOS - Service Requests / IKOS - Servis Talepleri

- `GET /api/v1/ikos/service-requests` - List service requests
- `GET /api/v1/ikos/service-requests/:id` - Get service request by ID
- `POST /api/v1/ikos/service-requests` - Create service request
- `PUT /api/v1/ikos/service-requests/:id` - Update service request
- `PUT /api/v1/ikos/service-requests/:id/status` - Update service request status

#### Synchronization / Senkronizasyon

- `POST /api/v1/sync` - Create sync log and queue sync
- `GET /api/v1/sync/logs` - Get sync logs

---

### Frontend Features / Ön Uç Özellikleri

#### User Interface / Kullanıcı Arayüzü

- **Modern React UI**: Clean and intuitive interface
- **Responsive Design**: Works on desktop and mobile devices
- **Tab-Based Navigation**: Easy module switching
- **Permission-Based Access**: UI adapts based on user permissions
- **Real-Time Updates**: Live data updates
- **Search & Filter**: Advanced search and filtering capabilities
- **Pagination**: Efficient data loading

- **Modern React Arayüzü**: Temiz ve sezgisel arayüz
- **Duyarlı Tasarım**: Masaüstü ve mobil cihazlarda çalışır
- **Sekme Tabanlı Navigasyon**: Kolay modül değiştirme
- **İzin Tabanlı Erişim**: Kullanıcı izinlerine göre uyarlanan arayüz
- **Gerçek Zamanlı Güncellemeler**: Canlı veri güncellemeleri
- **Arama ve Filtreleme**: Gelişmiş arama ve filtreleme özellikleri
- **Sayfalama**: Verimli veri yükleme

#### Components / Bileşenler

1. **Login Component**: User authentication
2. **Products Component**: Product CRUD operations
3. **Orders Component**: Order management and tracking
4. **Inventory Component**: Stock management and movements
5. **Pricing Component**: Price rule management
6. **Cases Component**: Case management and tracking
7. **Contracts Component**: Contract management
8. **ServiceRequests Component**: Service request management
9. **AyarModal Component**: API configuration

---

### Security Features / Güvenlik Özellikleri

- **Rate Limiting**: API request throttling (1000 req/15min dev, 100 req/15min prod)
- **Helmet.js**: HTTP security headers
- **CORS Configuration**: Cross-origin resource sharing control
- **Input Validation**: Express Validator for request validation
- **JWT Authentication**: Secure token-based authentication
- **Password Hashing**: bcryptjs for password security
- **Error Handling**: Centralized error handling with logging

- **Hız Sınırlama**: API istek kısıtlaması (geliştirme: 1000 istek/15dk, üretim: 100 istek/15dk)
- **Helmet.js**: HTTP güvenlik başlıkları
- **CORS Yapılandırması**: Çapraz kaynak paylaşım kontrolü
- **Girdi Doğrulama**: İstek doğrulama için Express Validator
- **JWT Kimlik Doğrulama**: Güvenli token tabanlı kimlik doğrulama
- **Şifre Karma**: Şifre güvenliği için bcryptjs
- **Hata Yönetimi**: Loglama ile merkezi hata yönetimi

---

### Performance Optimizations / Performans Optimizasyonları

- **Redis Caching**: Frequently accessed data caching
- **Database Indexing**: Optimized database queries
- **Connection Pooling**: Efficient database connections
- **Pagination**: Efficient data loading
- **Background Processing**: Async job processing with Bull queues
- **Lazy Loading**: On-demand data loading

- **Redis Önbellekleme**: Sık erişilen verilerin önbelleğe alınması
- **Veritabanı İndeksleme**: Optimize edilmiş veritabanı sorguları
- **Bağlantı Havuzlama**: Verimli veritabanı bağlantıları
- **Sayfalama**: Verimli veri yükleme
- **Arka Plan İşleme**: Bull kuyrukları ile asenkron iş işleme
- **Tembel Yükleme**: İsteğe bağlı veri yükleme

---

### Installation & Setup / Kurulum ve Yapılandırma

#### Prerequisites / Ön Gereksinimler

- Node.js >= 18.0.0
- PostgreSQL >= 14
- Redis >= 6.0
- npm >= 8.0.0

#### Quick Start with Docker / Docker ile Hızlı Başlangıç

```bash
# Clone repository
git clone <repository-url>
cd erp

# Start services with Docker Compose
docker-compose up -d

# Install dependencies
npm install

# Generate Prisma Client
npm run prisma:generate

# Run migrations
npm run prisma:migrate

# Seed database (optional)
npm run seed:test

# Start backend
npm run dev

# Start frontend (in another terminal)
cd frontend
npm install
npm run dev
```

#### Manual Setup / Manuel Kurulum

```bash
# Backend setup
npm install
cp .env.example .env
# Edit .env with your configuration
npm run prisma:generate
npm run prisma:migrate
npm run dev

# Frontend setup
cd frontend
npm install
npm run dev
```

#### Environment Variables / Ortam Değişkenleri

**Backend (.env)**
```env
DATABASE_URL="postgresql://user:password@localhost:5432/erp_db"
REDIS_HOST=localhost
REDIS_PORT=6379
PORT=3000
NODE_ENV=development
API_VERSION=v1
JWT_SECRET=your-secret-key
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=1000
FRONTEND_URL=http://localhost:3001
```

**Frontend**
- API URL is configurable via Settings modal
- Default: `http://localhost:3000/api/v1`

---

### Testing / Test Etme

#### Test Data / Test Verileri

```bash
# Load test data
npm run seed:test
```

This creates:
- 8 sample products
- 5 price rules
- 4 orders
- 3 contracts
- 4 cases
- 4 service requests
- Inventory movements and reservations

Bu şunları oluşturur:
- 8 örnek ürün
- 5 fiyat kuralı
- 4 sipariş
- 3 sözleşme
- 4 durum
- 4 servis talebi
- Stok hareketleri ve rezervasyonlar

#### Running Tests / Testleri Çalıştırma

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Generate coverage report
npm run test:coverage
```

---

### Deployment / Dağıtım

#### Azure Deployment / Azure Dağıtımı

The system is ready for Azure deployment:

Sistem Azure dağıtımı için hazırdır:

1. **Azure Resources**:
   - Azure PostgreSQL Database
   - Azure Redis Cache
   - Azure App Service

2. **Configuration**:
   - Set environment variables in Azure App Service
   - Configure connection strings
   - Set up CI/CD pipeline

3. **Deployment Steps**:
   ```bash
   npm run build
   # Deploy to Azure using Azure CLI or GitHub Actions
   ```

---

### Documentation / Dokümantasyon

The project includes comprehensive documentation:

Proje kapsamlı dokümantasyon içerir:

- `README.md` - General project information
- `PROJECT_OVERVIEW.md` - Detailed project overview
- `ARCHITECTURE.md` - Architecture details
- `AUTH_SETUP.md` - Authentication setup guide
- `DATABASE_SETUP.md` - Database setup guide
- `DOCKER_COMPOSE_GUIDE.md` - Docker Compose guide
- `MULTI_TENANT_SETUP.md` - Multi-tenant setup
- `TEST_SCENARIOS.md` - Test scenarios
- And more...

---

### Future Enhancements / Gelecek Geliştirmeler

Planned features:

Planlanan özellikler:

- **File Storage Integration**: Azure Blob Storage for attachments
- **Advanced Reporting**: Business intelligence and analytics
- **API Documentation**: Swagger/OpenAPI documentation
- **Webhooks**: Event notifications for external systems
- **GraphQL API**: Flexible data querying
- **Mobile App**: Native mobile application
- **Advanced Search**: Full-text search capabilities
- **Email Notifications**: Automated email notifications
- **Dashboard Analytics**: Real-time analytics dashboard

- **Dosya Depolama Entegrasyonu**: Eklentiler için Azure Blob Storage
- **Gelişmiş Raporlama**: İş zekası ve analitik
- **API Dokümantasyonu**: Swagger/OpenAPI dokümantasyonu
- **Webhooks**: Harici sistemler için olay bildirimleri
- **GraphQL API**: Esnek veri sorgulama
- **Mobil Uygulama**: Yerel mobil uygulama
- **Gelişmiş Arama**: Tam metin arama yetenekleri
- **E-posta Bildirimleri**: Otomatik e-posta bildirimleri
- **Dashboard Analitik**: Gerçek zamanlı analitik paneli

---

### License / Lisans

MIT License

---

### Support / Destek

For issues, questions, or contributions:

Sorunlar, sorular veya katkılar için:

- Open an issue on GitHub
- Review the documentation
- Check test scenarios
- Contact the development team

- GitHub'da bir sorun açın
- Dokümantasyonu inceleyin
- Test senaryolarını kontrol edin
- Geliştirme ekibiyle iletişime geçin

---

**Last Updated / Son Güncelleme**: 2024-01-15

**Version / Versiyon**: 1.0.0

**Status / Durum**: Production Ready ✅ / Üretime Hazır ✅

