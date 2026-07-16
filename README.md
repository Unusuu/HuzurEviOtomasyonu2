# Huzurevi Otomasyonu

C# Windows Forms ve SQL Server ile geliştirilmiş, huzurevi operasyonlarını tek masaüstü uygulamasında yönetmeyi amaçlayan otomasyon projesi.

> Proje durumu: Akademik/demo amaçlı bir uygulamadır. Veritabanı kurulum betiği depoda bulunmadığı için uygulama, uyumlu bir `HuzurEviDB` şeması hazırlanarak çalıştırılabilir.

## Özellikler

- Kullanıcı girişi ve yetki seviyesine göre menü görünürlüğü
- Sakin kaydı, listeleme ve güncelleme işlemleri
- Personel ekleme ve personel listesi
- Oda durumu ve oda değişikliklerinin yönetimi
- İlaç takip kayıtları
- Yemek listelerinin oluşturulması ve görüntülenmesi
- Etkinlik ve katılımcı yönetimi
- Ziyaretçi kayıtları
- Form alanları için TC kimlik, telefon, e-posta ve ad/soyad kontrolleri

## Teknolojiler

- C#
- .NET Framework `4.7.2`
- Windows Forms
- ADO.NET (`System.Data.SqlClient`)
- Microsoft SQL Server

## Gereksinimler

- Windows
- Visual Studio 2019 veya 2022
- **.NET desktop development** iş yükü
- .NET Framework 4.7.2 Developer Pack
- SQL Server / SQL Server Express

## Kurulum

```bash
git clone https://github.com/Unusuu/HuzurEviOtomasyonu2.git
```

1. SQL Server üzerinde `HuzurEviDB` adlı veritabanını ve uygulamanın beklediği tabloları oluşturun.
2. Gerekirse `HuzurEviOtomasyonu2/DatabaseConnection.cs` içindeki bağlantı bilgisini kendi SQL Server örneğinize göre düzenleyin.
3. `HuzurEviOtomasyonu2.sln` dosyasını Visual Studio ile açın.
4. Assembly referanslarının yüklendiğini doğrulayın.
5. Projeyi **Start** ile çalıştırın.

Uygulama varsayılan olarak şu bağlantıyı kullanır:

```text
Server=localhost;Database=HuzurEviDB;Trusted_Connection=True;
```

Kodun beklediği başlıca tablolar: `Kullanicilar`, `Personel`, `Yaslilar`, `Odalar`, `OdaDegisiklikleri`, `IlacTakip`, `YemekListesi`, `Etkinlikler`, `EtkinlikKatilim` ve `Ziyaretciler`.

## Proje yapısı

```text
HuzurEviOtomasyonu2/
├── LoginForm.cs                 # Kullanıcı girişi
├── MainForm.cs                  # Ana menü ve alt formlar
├── DatabaseConnection.cs        # SQL Server bağlantı yardımcıları
├── Validators.cs                # Girdi doğrulamaları
├── Yasli*.cs                    # Sakin işlemleri
├── Personel*.cs                 # Personel işlemleri
├── Oda*.cs                      # Oda yönetimi
├── IlacTakip*.cs                # İlaç takibi
├── YemekListesi*.cs             # Yemek listeleri
├── Etkinlik*.cs                 # Etkinlik yönetimi
└── ZiyaretciForm.cs             # Ziyaretçi kayıtları
```

## Güvenlik notu

Mevcut giriş akışı parolaları doğrudan karşılaştırır. Gerçek kullanıcı verileriyle kullanmadan önce parola hashleme, gizli yapılandırma yönetimi, rol/yetki kontrolleri ve parametrik sorgu kullanımının tüm veri erişim katmanında uygulanması gerekir.

## Lisans

Bu depoda henüz bir lisans dosyası bulunmuyor.
