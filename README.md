# Nowadays

Şirket, proje ve çalışan takibi için katmanlı bir ASP.NET Core uygulaması. Mayıs 2024'te yazdım, commit geçmişi o döneme ait. MVC arayüzü ile REST API aynı servis ve veri katmanını paylaşıyor.

## Neler var?

- Şirket ekleme, güncelleme, silme
- Şirkete bağlı projeler, projeye bağlı çalışanlar
- Listeleme ve silme için REST API, Swagger ekranıyla

## Katmanlar

```
Entity           Modeller, DTO'lar, istek parametreleri
Repositores      EF Core context, migration'lar, repository deseni
Service          İş kuralları
Presentation     MVC arayüzü
NowaDaysWebApi   REST API
```

## Çalıştırma

.NET 6 SDK ve SQL Server gerekir. `Presentation` ve `NowaDaysWebApi` klasörlerindeki `appsettings.json` dosyalarında `sqlConnection` değerini kendi sunucuna göre düzenle.

```
dotnet tool install --global dotnet-ef --version 6.0.36
dotnet ef database update --project Repositores --startup-project Presentation
dotnet run --project Presentation
```

API için: `dotnet run --project NowaDaysWebApi`

## Bugün olsa farklı yapardım

- Silme işlemleri GET ile çalışıyor, POST olmalı
- API'de giriş kontrolü yok
- Çalışan ekranları servis katmanı yerine doğrudan repository kullanıyor
- .NET 6'nın destek süresi doldu

Bunların düzeltilmiş halini daha yeni projelerimde görebilirsin: [Vitrin-ECommerce](https://github.com/kayayusufsahin/Vitrin-ECommerce), [RandevuApi](https://github.com/kayayusufsahin/RandevuApi)
