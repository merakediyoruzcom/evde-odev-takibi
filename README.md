# Evde Ödev Takibi (Android APK · Sürüm 1.3)

**Veli ve yapay zekâ için haftalık çalışma, değerlendirme, telafi ve aile raporu uygulaması.**

Bu Android uygulaması, [Evde Ödev Takibi Kılavuzu (Sürüm 1.3)](https://afethoca.buraksu.com/afet-hoca.md) esas alınarak tamamen çevrimdışı (internetsiz) ve gizlilik odaklı çalışacak şekilde geliştirilmiştir.

## Kurulum (APK İndir)

1. Doğrudan imzalı APK dosyasını indirin: **[evde-odev-takibi-v1.3.0.apk](https://github.com/merakediyoruzcom/evde-odev-takibi/raw/main/releases/evde-odev-takibi-v1.3.0.apk)** (Android 8.0+, ~39 KB)
2. İndirilen APK dosyasına dokunun (gerekirse *"Bilinmeyen kaynaklardan uygulama yükleme"* iznini onaylayın).
3. Uygulama tamamen çevrimdışı çalışır; veriler yalnızca cihazınızda (`localStorage`) tutulur.

## Özellikler

- **0 · Profil & Tanıma**: Çoklu çocuk profili (gerçek ad/okul gerektirmeden), kaynak tercihi (`AI ile özgün sorular`, `Karma`, `Yalnız kendi kaynaklarım`), günlük süre sınırı, beceri matrisi ve 10 dk puansız tanıma çalışması seçeneği.
- **Plan & Öğrenci Kitapçığı**: Günlük süre kontrolü, veli onayı, sabit soru kodları (`H01-M01`), Android yerel yazdırma / PDF kaydetme (`PrintManager`) ile **A4 Öğrenci Kitapçığı** ve ayrı **Veli Kaynak Listesi**.
- **1 · İlk Değerlendirme**: Ders bazlı ayrı ölçüm (`Doğru / (Doğru + Yanlış)` ve ham sayılar), boş/belirsiz/eksik ayrımı.
- **2 · Hafta Sonu Telafisi**: Yanlış ve boş maddeleri tek tıkla Cumartesi/Pazar **Cevapsız Telafi Kitapçığı**na aktarma.
- **3 · Telafi Sonuçları & Çözüm Kartları**: Yalnız telafide kalan yanlış ve boş sorular için iki sütunlu A4 öğrenci çözüm kartları.
- **4 · Pazar Aile Raporu**: Ders bazlı karşılaştırma grafiğiyle 2 sayfalık yazdırılabilir Aile Raporu.
- **5 · Yeni Hafta & Kayıt**: `%40 / %35 / %25` dağılım planlayıcısı, hazır veli mesajları, **Kaldığınız Yerden Devam Edin** kaydı kopyalama/paylaşma ve JSON yedekleme.

## Kaynaktan Derleme

Gereksinimler: JDK 17+, Android SDK (API 35), Gradle 8.8+.

```bash
gradle assembleRelease
```
