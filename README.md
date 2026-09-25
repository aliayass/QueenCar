# QueenCar

QueenCar, ASP.NET Core (.NET 8) ile geliştirilmekte olan bir web uygulaması projesidir. Proje; Web API, MVC Web UI, uygulama katmanı, domain modelleri ve persistence (EF Core) bileşenlerinden oluşur. Proje halen aktif geliştirme aşamasındadır ve şu an tam olarak tamamlanmamıştır — üretim ortamı için hazır değildir.

**Teknolojiler:**
- **.NET:** net8.0
- **Web:** ASP.NET Core Web API ve ASP.NET Core MVC (Razor)
- **ORM:** Entity Framework Core (SQL Server hedeflenmiş paketler)
- **Mimari:** Katmanlı (Presentation, Core/Application, Domain, Infrastructure/Persistence)
- **Diğer:** MediatR (CQRS tarzı handler kullanımına dair örnekler)

**Depo Yapısı (özet):**
- **Solution:** QueenCar.sln
- **Core:** [Core/QueenCar.Application](Core/QueenCar.Application/QueenCar.Application.csproj) ve [Core/QueenCar.Domain](Core/QueenCar.Domain/QueenCar.Domain.csproj)
- **Infrastructure:** [Infrastucture/QueenCar.Persistence](Infrastucture/QueenCar.Persistence/QueenCar.Persistence.csproj)
- **Frontends:** [Frontends/QueenCar.WebUI](Frontends/QueenCar.WebUI/QueenCar.WebUI.csproj) (MVC)
- **Presentation (API):** [Presentation/QueenCar.WebApi](Presentation/QueenCar.WebApi/QueenCar.WebApi.csproj)
- **DTO projeleri:** [Frontends/QueenCar.Dto](Frontends/QueenCar.Dto/QueenCar.Dto.csproj)

**Mevcut Durum ve Notlar:**
- Proje .NET 8 ile hedeflenmiştir (bkz. ilgili .csproj dosyaları).
- API ve Web UI temel yapılandırması, controller/handler kayıtları ve bağımlılık enjeksiyonu örnekleri mevcuttur.
- Veritabanı erişimi için EF Core konfigürasyonu ve paket referansları eklenmiştir; ancak connection string ve migration durumları projenin yerel ayarlarına göre tamamlanmalıdır.
- Bazı özellikler (ör. eksik view'lar, eksik validasyon, eksik entegrasyon testleri) geliştirme aşamasındadır.

**Hızlı Başlangıç (geliştirici makinesi):**
1. Gereksinimler:
	- .NET SDK 8.x yüklü olmalı
	- SQL Server veya tercih edilen bağlantı noktası (connection string ayarlanmalı)

2. Projeyi restore ve build et:

```bash
dotnet restore
dotnet build
```

3. Web API'yi çalıştırma (varsayılan):

```bash
cd Presentation/QueenCar.WebApi
dotnet run
```

4. Web UI'yi çalıştırma:

```bash
cd Frontends/QueenCar.WebUI
dotnet run
```

5. Veritabanı migrasyonları (EF Core tools yüklüyse):

```bash
dotnet ef migrations add InitialCreate --project Infrastucture/QueenCar.Persistence --startup-project Presentation/QueenCar.WebApi
dotnet ef database update --project Infrastucture/QueenCar.Persistence --startup-project Presentation/QueenCar.WebApi
```

Not: Yukarıdaki komutlar çalışma dizinine ve proje yapılandırmanıza göre uyarlanmalıdır. Connection string `appsettings.json` veya geliştirme ortamı değişkenlerinde ayarlanmalıdır.

**Geliştirme ve Katkı Rehberi:**
- Proje aktif olarak geliştirilmektedir; katkılar, yeni özellik talepleri veya hata düzeltmeleri memnuniyetle kabul edilir.
- Yeni bir özellik eklemeden önce issue açıp kısa bir taslak paylaşmanız önerilir.
- Kod standartları ve branch stratejisi için basit bir PR şablonu ile çalışabilirsiniz.

**İletişim:**
- Proje sahibi veya sorumlu geliştirici bilgisi README içinde belirtilmemiştir — iletişim bilgisi eklenecek.

**Lisans:**
- Lisans belirtilmemiştir (TBD).

--
Bu README, projeyi inceleyip hızlı başlamanız için temel bilgiler sağlar. İsterseniz README'yi daha da genişletip, proje kurulumu, CI, test komutları ve örnek veri ekleyebilirim.