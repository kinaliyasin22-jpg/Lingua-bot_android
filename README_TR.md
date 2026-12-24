# LinguaBot — Yerel Android Uygulaması (Kotlin)

Bu proje, başka bir uygulama açıkken bile **arka planda çalışabilen** ve Android'in gerçek **`ACTION_SCREEN_OFF` / `ACTION_SCREEN_ON`** olaylarını dinleyerek **yalnızca telefon ekranı kapandığında duran** yerel Android sürümüdür.

## Kurulum ve APK Alma

1. **Android Studio** programını açın ve bu klasörü (`LinguaBot_Android`) seçin.
2. Gradle senkronizasyonunun tamamlanmasını bekleyin.
3. Telefonunuzu USB ile bağlayın (Geliştirici Seçenekleri → USB Hata Ayıklama açık olsun) ve **Run (▶)** tuşuna basın — veya üst menüden **Build → Build Bundle(s) / APK(s) → Build APK(s)** ile doğrudan telefona yüklenebilir APK dosyasını üretin.
4. Uygulamayı telefonda açıp mikrofon ve bildirim izinlerini verin.

## Özellikler
- **Foreground Service (`microphone`)**: Başka bir uygulamaya geçtiğinizde bile çalışmaya devam eder.
- **Ekran Kilidi Algılama (`BroadcastReceiver`)**: Ekran kapandığı anda (`ACTION_SCREEN_OFF`) mikrofonu ve sesli yanıtı hemen durdurur; ekran açıldığında (`ACTION_SCREEN_ON`) kaldığı yerden devam eder.
- **Ekstra · Sesli Yanıt**: Varsayılan olarak kapalıdır; isterseniz anahtardan açabilirsiniz.
