# BIST Sinyal 0.1

Android 8+ için deneysel günlük tarayıcı. Kaynak proje; derlenmiş APK değildir.

## APK üretimi
Android Studio'da bu klasörü açın; JDK 17, Android SDK 35 ve Gradle 8.9 kullanın. `gradle :app:assembleDebug` komutuyla `app/build/outputs/apk/debug/app-debug.apk` oluşur.
Alternatif: projeyi kendi GitHub deponuza yükleyin (gizli dosyalar dahil). Actions > APK build > Run workflow; tamamlanınca Artifacts bölümünden BistSinyal-debug dosyasını indirin. Actions kullanım kotası/ücretleri hesabınıza bağlıdır.

## Sınırlamalar
Yahoo Finance herkese açık grafik uç noktasını kullanmayı dener; resmi veya garantili API değildir, engellenebilir, gecikebilir, kullanım koşullarını kontrol edin. BIST 100 listesi Temmuz 2026 tarihli üçüncü taraf örneğidir, güncel üyelik doğrulanmamıştır; uygulamada düzenlenebilir. Liste kaynağı: https://github.com/mertzas/financial-engine/blob/main/bist100_universe.py
Günlük mumlar (son mum tamamlanmamış olabilir); EMA20/50, MACD 12/26/9, RSI14, 20 günlük hacim oranı, ATR14. Puan bir olasılık değildir. AL: trend 35, MACD 25, RSI 20, hacim 20; >=80. SAT uyarısı fiyat EMA20 altında ve MACD sinyal altında. Stop/hedef son fiyat +/- ATR katlarıdır; emir fiyatı veya garanti değildir. Sinyaller test edilmemiştir. Fiyat düzeltmeleri, kurumsal işlemler, komisyon, kayma ve fiyat limitleri hesaba katılmamıştır. Canlı veri, arka plan bildirimleri, portföy, backtest ve endeks filtresi bu sürümde yoktur. Otomatik emir göndermez. Gerçek para ile kullanmadan önce test edin.
