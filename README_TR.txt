SECRET LIFE: KASABA GÜNLÜKLERİ — ANDROID PROJESİ

Bu ZIP, mevcut HTML prototipini Android WebView uygulamasına sarar.
İçinde önceden derlenmiş APK yoktur; APK'yı Android Studio ile oluşturman gerekir.

GEREKENLER
- Bilgisayar (Windows, macOS veya Linux)
- Android Studio
- Android SDK (Android Studio kurulum sihirbazından yüklenebilir)
- JDK 17 (Android Studio ile gelen JBR kullanılabilir)

APK OLUŞTURMA
1. ZIP dosyasını bilgisayarında bir klasöre çıkart.
2. Android Studio'yu aç.
3. "Open" seçeneğiyle SecretLifeAndroid klasörünü seç.
4. Gradle senkronizasyonunun bitmesini bekle. SDK 35 istenirse Android Studio'nun SDK Manager bölümünden yükle.
5. Üst menüden Build > Build Bundle(s) / APK(s) > Build APK(s) seç.
6. İşlem bitince çıkan bildiride "locate" seçeneğine tıkla.
   APK genellikle app/build/outputs/apk/debug/app-debug.apk konumunda olur.
7. APK'yı Android telefonuna aktar. Telefonda yalnızca güvendiğin kendi oluşturduğun APK'yı kur ve Android'in gösterdiği kurulum izinlerini dikkatlice incele.

NOTLAR
- Bu, ilk 2D HTML prototipinin Android kabuğudur; henüz gerçek 3D oyun değildir.
- Oyun çevrimdışı çalışacak şekilde yerel HTML dosyasından açılır.
- Android Studio/SDK sürümleri değişebilir; derleme hatası olursa hata metnini paylaşarak düzeltmeye yardımcı olabilirim.
