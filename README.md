# 🏨 Personel Vardiya Yönetim Sistemi

Flutter ile geliştirilmiş cross-platform personel vardiya yönetim uygulaması. Otel işletmelerinin teknik departmanları için haftalık vardiya planlama, personel yönetimi ve aylık puantaj raporları oluşturma özellikleri sunar.

## ✨ Özellikler

- 👥 **Personel Yönetimi**: Personel ekleme, düzenleme ve silme
- 📅 **Haftalık Vardiya Planlama**: Haftalık çalışma çizelgesi oluşturma ve düzenleme
- 🎯 **Vardiya Türleri**: A (08:00-16:00), B (16:00-24:00), C (24:00-08:00), D (Diğer)
- 🏖️ **İzin Yönetimi**: OFF, Ücretli İzin, Ücretsiz İzin, Raporlu, Resmi Tatil
- 📊 **Aylık Raporlar**: PDF ve Excel formatında puantaj raporları
- 📄 **Excel Şablon Desteği**: Formül korunması ile Excel şablonları üzerine yazma
- 🎨 **Renk Kodlaması**: Vardiya ve izin türleri için görsel renk kodlaması

## 🛠️ Teknolojiler

- **Flutter**: ^3.8.1 - Cross-platform UI framework
- **Riverpod**: ^3.0.3 - State Management
- **Hive**: ^1.1.0 - Local NoSQL Database
- **PDF**: ^3.11.3 - PDF oluşturma
- **Excel**: ^4.0.6 & Syncfusion XlsIO - Excel işlemleri
- **Intl**: ^0.20.2 - Tarih formatlama ve yerelleştirme

## 📱 Desteklenen Platformlar

- ✅ Android
- ✅ iOS
- ✅ Windows
- ✅ macOS
- ✅ Linux

## 🏗️ Mimari

Uygulama **Clean Architecture** prensiplerine uygun olarak katmanlı bir yapıda tasarlanmıştır:

```
lib/
├── core/              # Çekirdek yapı (sabitler, tema, utils)
├── data/              # Veri katmanı (models, repositories, services)
└── presentation/      # Sunum katmanı (providers, screens, widgets)
```

## 🚀 Kurulum

1. Projeyi klonlayın:
```bash
git clone https://github.com/kullanici-adi/personel_tracking.git
cd personel_tracking
```

2. Bağımlılıkları yükleyin:
```bash
flutter pub get
```

3. Hive adaptörlerini oluşturun:
```bash
flutter pub run build_runner build
```

4. Uygulamayı çalıştırın:
```bash
flutter run
```

## 📖 Kullanım

### Personel Ekleme
Ana ekrandan "PERSONELLER" butonuna tıklayarak personel listesine ulaşabilir, yeni personel ekleyebilir veya mevcut personelleri düzenleyebilirsiniz.

### Haftalık Plan Yapma
"Haftalık Plan Yap" ekranından:
- Tarih seçerek istediğiniz haftayı görüntüleyebilirsiniz
- Personel ve gün kesişimindeki hücrelere tıklayarak vardiya/izin atayabilirsiniz
- Şablon butonu ile otomatik vardiya planı oluşturabilirsiniz
- Excel olarak dışa aktarabilirsiniz

### Aylık Rapor Oluşturma
"Aylık Rapor / PDF" ekranından:
- Ay navigasyonu ile istediğiniz ayı seçebilirsiniz
- PDF oluşturup yazdırabilirsiniz
- Excel formatında indirebilirsiniz (şablon üzerine yazılır)

## 📁 Proje Yapısı

Detaylı proje açıklaması için [PROJE_AÇIKLAMASI.md](PROJE_AÇIKLAMASI.md) dosyasına bakabilirsiniz.

## 📝 Lisans

Bu proje özel bir projedir.

## 👤 Geliştirici

Rizom Village Assos Hotel - Teknik Departman için geliştirilmiştir.

