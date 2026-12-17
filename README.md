# sinav-hazirlama-programi

Öğretmenler için C# Windows Forms ile yazılmış **sınav hazırlama programı**. Veriler SQL Server'da saklanır.

## Özellikler

- Kullanıcı girişi ve kullanıcı ekleme
- Ders ve branş yönetimi
- Klasik ve test (çoktan seçmeli) soru ekleme, güncelleme
- Soru havuzundan klasik ya da test sınavı hazırlama
- Hakkımızda ve iletişim ekranları

## Gereksinimler

- Windows, Visual Studio (`sinavHazirlamaProgrami.sln`) ve .NET Framework
- SQL Server (yerel örnek, `.`)

## Kurulum

1. SQL Server'da `SinavProgrami` adlı bir veritabanı oluşturup `Database.bak` yedeğini geri yükleyin.
2. Bağlantı dizesi `sinavHazirlamaProgrami/baglatistr.cs` içindedir; varsayılanı Windows kimlik doğrulamasıyla `server=.` kullanır. Kendi ortamınıza göre düzenleyin.
3. Çözümü Visual Studio ile açıp derleyin ve çalıştırın.
