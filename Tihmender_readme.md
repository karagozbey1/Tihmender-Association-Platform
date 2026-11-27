# TİHMENDER — Kurumsal Dernek Web Platformu ve Yönetim Sistemi

> **Erişim ve Şeffaflık Notu:** Bu platform Tuzla İmam Hatipliler mezunları ve Mensupları Derneği için canlı üretim ortamında çalışan kurumsal bir sistem olduğundan kaynak kodları özel bir depoda tutulmaktadır. Bu doküman, sistemin katmanlı yazılım mimarisini, veri modelini, güvenlik sertleştirmelerini, Nginx tabanlı dağıtım kurgusunu ve çok katmanlı test otomasyonunu teknik açıdan incelemek isteyen mühendisler ve yöneticiler için hazırlanmıştır.

## Proje Özeti ve Çözdüğü Problem

Dernekler ve sivil toplum kuruluşları çoğu zaman halka açık kurumsal web sitelerini, üye kayıtlarını, etkinlik görevlendirmelerini ve dönemsel aidat tahsilatlarını birbirinden kopuk araçlarla yönetmek zorunda kalır. Bu parçalı yapı hem içerik güncellemelerini yavaşlatır hem de finansal ve operasyonel süreçlerde izlenebilirliği azaltır. TİHMENDER platformu, kamuya açık kurumsal web sitesi ile `Admin`, `Leader` ve `Member` rollerine ayrılmış yönetim panellerini tek bir bütünleşik ekosistemde toplar.

Sistem; üye ve lider yönetimi, etkinlik, ekip ve görev takibi, dönemsel aidat ve ödeme kayıtları, haber, proje, duyuru, toplantı notu, medya kütüphanesi, yönetim kurulları, okullar ve sponsor içeriklerinin tek merkezden yönetilmesini sağlar. Arka uç tarafı ASP.NET Core 8.0 Web API ve PostgreSQL 16 üzerinde katmanlı bir mimariyle, ön yüz tarafı ise Blazor WebAssembly tek sayfa uygulaması olarak inşa edilmiştir. Tüm bileşenler aynı kaynak alanı altında çalışan Nginx ters vekil sunucusu ve çok aşamalı Docker konteynerleriyle üretim ortamında hizmet verir.

## Sistem Mimarisi ve Aynı Kaynaklı Dağıtım Kurgusu

Çözüm, tek yönlü bağımlılık disiplinine sahip dört katmanlı bir arka uç monoliti ile bağımsız bir Blazor WebAssembly istemcisinden oluşur. Arka uç bağımlılıkları `Association.API` katmanından `Association.Services`, `Association.DataAccess` ve `Association.Core` katmanlarına doğru akar. Ön yüz uygulaması olan `Association.UI` yalnızca `Association.Core` varlık tanımlarına referans verir ve tüm veri işlemlerini durumsuz HTTP ve JSON sözleşmeleri üzerinden yürütür. Kod tabanında WebSocket, SignalR veya harici ödeme ve e-posta geçidi bağlantısı bulunmaz; bildirimler dahil tüm veri akışı REST API uç noktaları üzerinden yönetilir.

```mermaid
flowchart TB
    subgraph Client["Tarayıcı — Blazor WebAssembly SPA"]
        Pages["59 Alan Sayfası ve 5 Layout\nAdmin, Leader, Member ve Public"]
        Guards["RoleGuard ve PermissionGuard\n2 Dakikalık İzin Yenileme"]
        HttpPipe["25 Tipli API İstemcisi ve\nAuthorizedHttpMessageHandler"]
    end

    subgraph Edge["Nginx 1.27 Reverse Proxy — Same-Origin"]
        Static["Blazor WASM Statik Dosyalar\ngzip_static ve 1 Yıl Immutable Cache"]
        Proxy["Reverse Proxy Yönlendirmesi\n/api, /uploads ve /media — 50 MB Sınır"]
    end

    subgraph Backend["ASP.NET Core 8.0 Web API — Non-Root Docker Container"]
        Middleware["Exception, RequestId, SecurityHeaders,\nSerilog ve FixedWindowRateLimiter"]
        API["32 REST API Controller\nRequirePermission Dinamik İzin Filtresi"]
        Services["İş Servisleri, AuditLog, IMemoryCache\nve SixLabors.ImageSharp Optimizasyon"]
        DataAccess["AppDbContext, EF Core 8\nGeneric Repository ve Unit of Work"]
    end

    subgraph Storage["Veri ve Kalıcı Hacimler"]
        PG[("PostgreSQL 16\n27 Domain Entity ve 24 Migration")]
        Disk[("Kalıcı Docker Hacimleri\napi-uploads ve api-logs")]
    end

    Client -->|"HTTPS Same-Origin"| Edge
    Edge --> Static
    Edge -->|"http://api:8080"| Proxy
    Proxy --> Middleware
    Middleware --> API
    API --> Services
    Services --> DataAccess
    DataAccess --> PG
    Services --> Disk
```

Arka uç veri erişim katmanında ihtiyaca uygun hibrit bir yaklaşım benimsenmiştir. Etkinlik ve üye operasyonları `IRepository` ve `IUnitOfWork` soyutlamaları üzerinden yürütülürken, yoğun sorgulama gerektiren içerik yönetimi, finans, medya ve yetki modülleri doğrudan `AppDbContext` ile çalışır. Tüm servis bağımlılıkları merkezi `ServiceRegistration` uzantısı aracılığıyla yapılandırılır. Ön yüz tarafında ise 25 ayrı alan istemcisi, `AuthorizedHttpMessageHandler` ara katmanı üzerinden sunucuyla haberleşir.

```mermaid
pie showData
    title Blazor WebAssembly Sayfa Dağılımı — Toplam 59 Alan Sayfası
    "Kamuya Açık Kurumsal Sayfalar" : 22
    "Yönetici Paneli Sayfaları" : 21
    "Lider Operasyon Sayfaları" : 8
    "Üye Paneli Sayfaları" : 8
```

Üretim dağıtımı Docker Compose üzerinde izole bir köprü ağı içinde çalışan üç konteynerden oluşur. PostgreSQL 16 servisi kalıcı veri hacmi ve sağlık kontrolüyle çalışır. API servisi üç aşamalı derleme sürecinden geçerek kök yetkisi olmayan `appuser` kullanıcısıyla ayağa kalkar ve kendi `/api/health` uç noktası üzerinden veritabanı erişimini doğrular. Nginx konteyneri ise Blazor WebAssembly derleme çıktılarını `gzip_static` sıkıştırması ve değişmez önbellek başlıklarıyla sunarken `/api/`, `/uploads/` ve `/media/` trafiğini aynı alan adı altından API servisine aktarır. Bu tasarım sayesinde ön yüz ile arka uç arasında çapraz kaynak gecikmesi ve ön denetim maliyeti ortadan kalkar.

## Kimlik Doğrulama, Yeniden Kullanım Tespiti ve Dinamik RBAC

Platformun kimlik ve yetkilendirme altyapısı ASP.NET Core Identity, HMAC-SHA256 imzalı kısa ömürlü JWT erişim belirteçleri ve veritabanında yalnızca SHA-256 özeti saklanan yenileme belirteçleri üzerine kurulmuştur. Erişim belirteçleri varsayılan olarak 15 dakika geçerlidir ve en az 256 bit uzunluğunda bir imza anahtarı gerektirir. Yenileme belirteçleri ise kriptografik rastgele üreteçle 64 bayt olarak üretilip 14 günlük ömürle zincirlenir.

```mermaid
sequenceDiagram
    autonumber
    participant UI as Blazor WebAssembly
    participant Handler as AuthorizedHttpMessageHandler
    participant Auth as AuthService ve TokenService
    participant DB as PostgreSQL RefreshTokens

    UI->>Handler: Korumalı API isteği başlatır
    Handler->>Auth: Mevcut Bearer JWT ile isteği iletir
    Auth-->>Handler: Süresi dolmuş belirteç nedeniyle 401 döner
    Handler->>Auth: Saklanan refresh token ile yenileme ister
    Auth->>DB: SHA-256 token özetini kontrol eder
    alt İptal Edilmiş Token Tekrar Kullanıldıysa
        Auth->>DB: Kullanıcının tüm aktif oturumlarını anında iptal eder
        Auth-->>Handler: Oturum ihlali nedeniyle 401 döner
        Handler->>UI: Yerel oturumu temizler ve giriş sayfasına yönlendirir
    else Geçerli Aktif Token İse
        Auth->>DB: Eski tokenı iptal eder ve yenisiyle zincirler
        Auth-->>Handler: Yeni JWT ve yeni refresh token döner
        Handler->>Auth: Orijinal HTTP isteğini klonlayıp yeni JWT ile tekrarlar
        Auth-->>UI: Başarılı yanıtı kesintisiz teslim eder
    end
```

Güvenlik mimarisi yalnızca kimlik doğrulamayla sınırlı değildir; üretim ortamında hatalı yapılandırmaları daha sunucu açılmadan yakalayan kapsamlı bir sertleştirme katmanı içerir:

* **Fail-Fast Üretim Güvenlik Kalkanı:** Geliştirme dışındaki ortamlarda JWT imza anahtarı eksikse veya 32 bayttan kısaysa, başlangıç veri tohumlama bayrağı açık bırakılmışsa, CORS listesinde yerel adres geçiyorsa, `AllowedHosts` joker karakter içeriyorsa veya veritabanı bağlantısı yer tutucu değer barındırıyorsa uygulama daha başlamadan istisna fırlatarak durur.

* **Dinamik İzin Matrisi ve Kaynak Düzeyinde Kontrol:** Klasik üçlü rol ayrımının ötesinde `RolePermissions` tablosunda yönetilen 29 ayrı izin anahtarı bulunur. `RequirePermissionAttribute` asenkron yetkilendirme filtresi her istekte kullanıcının rollerine bağlı izinleri doğrular; `Admin` rolü tüm izinlere doğrudan sahiptir. Ek olarak liderlerin yalnızca `EventLeader` tablosunda atandıkları etkinliklerin görev ve ekibini yönetebilmesi kaynak düzeyinde denetlenir ve üye oluşturma uç noktasından yönetici rolü atanması engellenir.

* **Çok Katmanlı API Sertleştirme ve Hız Sınırı:** İstek hattı sırasıyla merkezi hata yakalama, `X-Request-ID` korelasyon kimliğiyle Serilog yapısal loglama, güvenlik başlıkları ekleme ve IP bazlı sabit pencereli hız sınırlandırması katmanlarından geçer. Üretim ortamında kimlik uç noktaları dakikada 10, yenileme uç noktaları dakikada 20, kamuya açık uç noktalar ise dakikada 120 istekle sınırlandırılır. Hesap kilitleme politikası beş hatalı giriş denemesinde beş dakikalık bekleme uygular.

* **Sunucu Taraflı Görsel Optimizasyon ve Gizlilik Temizliği:** `ImageOptimizationService` sınıfı, `SixLabors.ImageSharp` kütüphanesiyle yüklenen her görselde yön düzeltmesi yapar; gizlilik ve dosya boyutu için EXIF, XMP, IPTC ve ICC üst verilerini tamamen temizler. Görseller `Lanczos3` algoritmasıyla yeniden boyutlandırılıp WebP biçimine dönüştürülür ve içerikler için otomatik olarak 1600x900 boyutunda 16:9 kapak görseli üretilir. Dosya silme işlemlerinde yol geçişi karakterleri engellenir; optimizasyon sırasında beklenmeyen bir hata oluşursa sistem orijinal dosyayı kaydederek kesintisiz geri dönüş sağlar.

## Veritabanı Tasarımı ve Sorgu Performansı

Veritabanı katmanı PostgreSQL 16 üzerinde Entity Framework Core 8 Code-First yaklaşımıyla yönetilir ve 24 migrasyon boyunca evrilmiş 27 alan varlığını, Identity tablolarını ve oturum yenileme kayıtlarını barındırır. Tüm alan varlıkları ortak `BaseEntity` temelinden türeyerek oluşturma ve güncelleme denetim alanlarını, yumuşak silme bayraklarını ve iyimser eşzamanlılık için `RowVersion` korumasını devralır.

```mermaid
erDiagram
    ApplicationUser ||--o{ RefreshToken : "oturum zinciri"
    ApplicationUser ||--o{ EventLeader : "etkinlik lideri"
    Event ||--o{ EventLeader : "atanan liderler"
    Event ||--o{ EventTask : "gorev listesi"
    Event ||--o{ EventTeamMember : "etkinlik ekibi"
    Event ||--o| MeetingNote : "tekil toplanti notu"
    EventTask ||--o{ TaskAssignment : "uye gorevlendirme"
    DuesPeriod ||--o{ MemberDues : "donemsel aidat"
    MemberDues ||--o{ Payment : "odeme gecmisi"
    MediaAlbum ||--o{ MediaAsset : "medya arsivi"
    Project ||--o{ ProjectImage : "proje galerisi"

    Event {
        uuid Id PK
        timestamptz StartAtUtc
        bool IsDeleted
        bytea RowVersion
    }
    MemberDues {
        uuid Id PK
        decimal Amount
        decimal PaidTotal
        string Status
    }
    Payment {
        uuid Id PK
        decimal Amount
        string Method
        uuid MemberDuesId FK
    }
    RefreshToken {
        uuid Id PK
        string TokenHash UK
        timestamptz RevokedAtUtc
        string ReplacedByTokenHash
    }
```

Yumuşak silinen kayıtların sorgulara sızmasını engellemek için tüm ilgili tablolarda küresel sorgu filtreleri tanımlıdır; ilişkisel tutarlılık adına `EventLeader` ve `TaskAssignment` tablolarında da üst etkinliğin silinme durumunu denetleyen eşleşen filtreler uygulanır. Finans modülünde tutarlar `decimal(18,2)` hassasiyetinde tutulur ve bir aidat kaydı kaldırılsa dahi `Payment` tablosundaki geçmiş ödeme kayıtları `SetNull` ilişkisiyle muhasebe izlenebilirliği için korunur. Salt okunur listelemelerde ve kontrol paneli özetlerinde `AsNoTracking`, veritabanı düzeyinde toplama fonksiyonları ve tek sorguda sözlük eşlemesi kullanılarak gereksiz sorgu tekrarları önlenir.

| Veri Modülü | Kapsanan Varlıklar | Öne Çıkan Şema ve Kısıt Tasarımı |
| :--- | :--- | :--- |
| Kimlik ve Yetki | `ApplicationUser`, `ApplicationRole`, `RefreshToken`, `RolePermission` | SHA-256 benzersiz token özeti, rol ve izin bileşik tekillik anahtarı ve IP izleme alanları |
| Etkinlik ve Ekip | `Event`, `EventLeader`, `EventTask`, `TaskAssignment`, `EventTeamMember` | Bileşik lider anahtarı, eşleşen yumuşak silme filtreleri ve görev tamamlama denetim alanları |
| Finans ve Aidat | `DuesPeriod`, `MemberDues`, `Payment` | Yıl ve ay tekilliği, üye ve dönem tekilliği, hassas parasal tip ve silinmeye karşı korumalı ödeme geçmişi |
| İçerik Yönetimi | `ContentCategory`, `SliderItem`, `News`, `Project`, `ProjectImage`, `Announcement`, `MeetingNote`, `CorporatePage` | Benzersiz slug indeksleri, etkinlik başına tekil toplantı notu ve sıralı galeri ilişkileri |
| Medya ve Kurumsal | `MediaAlbum`, `MediaAsset`, `BoardMember`, `Sponsor`, `School`, `ContactSubmission`, `Ayet`, `Hadis`, `AuditLog`, `AppSetting` | Kullanım analizi destekli medya kütüphanesi, önbellekli ayet ve hadis servisi ve denetim günlüğü |

## Çok Katmanlı Test Otomasyonu ve CI/CD Sürüm Kapısı

Platformun üretim kararlılığı, GitHub Actions üzerinde çalışan `final-test.yml` ve `prerelease.yml` boru hatlarıyla her değişiklikte otomatik olarak doğrulanır. Sürüm kapısı, gerçek bir PostgreSQL 16 servis konteyneri ayağa kaldırarak beş aşamalı denetimden geçmeyen hiçbir kodun yayınlanmasına izin vermez.

```mermaid
flowchart LR
    Trigger["GitHub Push veya PR\nPostgreSQL 16 Servis Konteyneri"] --> Stage1["1. .NET Build ve 18 xUnit\nEntegrasyon Test Sınıfı"]
    Stage1 --> Stage2["2. Playwright API ve\nSözleşme Testleri — 7 Spec"]
    Stage2 --> Stage3["3. Playwright E2E Smoke\nve Cross-Role Senaryoları"]
    Stage3 --> Stage4["4. Bağımlılık Güvenlik Taraması\nnpm audit ve dotnet vulnerable"]
    Stage4 --> Gate["5. Release Gate Onayı\nve k6 Yük Performans Testleri"]
```

Entegrasyon testleri katmanında yalnızca işlevsel doğrulama yapılmaz; özel geliştirilmiş bir `SqlCommandInterceptor` aracılığıyla gerçek PostgreSQL üzerinde üretilen SQL sorgu sayıları ve çalışma süreleri de ölçülerek N+1 sorgu regresyonları yakalanır. Playwright paketleri hem API sözleşmelerini hem de yönetici, lider ve üye rolleri arasındaki çapraz uçtan uca akışları denetler. Ön yayın hattında ise TypeScript tip kontrolüyle birlikte üç farklı `k6` performans betiği sistemin yük altındaki davranışını doğrular.

## Teknik Kod Tabanı Raporu ve Doğrulanmış Teknoloji Yığını

Aşağıdaki özet metrikler ve teknoloji envanteri, depodaki proje dosyaları, Docker tanımları ve CI/CD yapılandırmaları doğrudan incelenerek yalnızca aktif kullanılan bileşenleri içerecek şekilde çıkarılmıştır.

| Teknik Ölçüt | Doğrulanmış Değer | Kapsam Açıklaması |
| :--- | :--- | :--- |
| Çözüm Mimarisi | 4 Katman ve 1 SPA | Core, DataAccess, Services, API ve Blazor WebAssembly UI |
| API Yüzeyi | 32 REST Controller | Public, Auth, Admin, Leader, Member, Health ve FileUpload uç noktaları |
| Veritabanı Şeması | 27 Varlık ve 24 Migration | PostgreSQL 16 üzerinde küresel yumuşak silme ve `RowVersion` eşzamanlılık |
| Dinamik Yetkilendirme | 3 Rol ve 29 İzin Anahtarı | Veritabanı destekli RBAC matrisi ve etkinlik bazlı kaynak kontrolü |
| Otomatik Test Altyapısı | xUnit, Playwright ve k6 | 18 entegrasyon sınıfı, 14 API ve E2E spec dosyası, 3 performans betiği ve SQL interceptor |
| Üretim Konteynerleri | 3 Servisli Docker Compose | PostgreSQL 16, non-root .NET 8 API ve gzip destekli Nginx 1.27 |

| Mimari Katman | Aktif Kullanılan Teknolojiler |
| :--- | :--- |
| Arka Uç ve API | C#, .NET 8.0, ASP.NET Core Web API, ASP.NET Core Identity, JwtBearer, `IMemoryCache` ve Swashbuckle |
| Veri Erişim ve Veritabanı | PostgreSQL 16, Entity Framework Core 8.0.23 ve Npgsql |
| Görsel ve Gözlemlenebilirlik | `SixLabors.ImageSharp` 3.1.8, Serilog 10, Konsol ve Dosya Sinks ile Ortam, Süreç ve İş Parçacığı Zenginleştiricileri |
| Ön Yüz Uygulaması | Blazor WebAssembly .NET 8.0, Bootstrap 5.3.3, Bootstrap Icons ve Modüler CSS ile Vanilla JavaScript |
| Test ve Kalite Güvencesi | xUnit, `WebApplicationFactory`, FluentAssertions, SQLite ve PostgreSQL Testleri, Playwright TypeScript ve k6 |
| Dağıtım ve DevOps | Docker Çok Aşamalı Derleme, Docker Compose, Nginx 1.27 Reverse Proxy ve GitHub Actions |

## Altyapı ve Üretim Çalıştırma Referansı

Üretim ortamı, `.env` dosyasından okunan veritabanı kimlik bilgileri, en az 32 baytlık `JWT_SIGNING_KEY` anahtarı ve izin verilen CORS alan adlarıyla birlikte Docker Compose üzerinden başlatılır. Nginx üretim şablonu HTTP trafiğini kalıcı 301 yönlendirmesiyle HTTPS üzerine aktarır, Let's Encrypt sertifika doğrulamasını destekler ve TLS 1.2 ile 1.3 üzerinden HSTS uygular.

```bash
# PostgreSQL 16, non-root .NET 8 API ve Nginx Blazor WASM yığınını başlatma
docker compose up --build -d

# xUnit entegrasyon testlerini çalıştırma
dotnet test Association.IntegrationTests/Association.IntegrationTests.csproj
```

**Canlı Platform:** [www.tihmender.org.tr](https://www.tihmender.org.tr)  
**Geliştiren:** Yusuf Karagöz — Yazılım Mühendisi
