# Ejderha Avcısı: Android APK yapma

Gerekenler: Node.js (LTS) ve Android Studio (https://developer.android.com/studio)

1. Bu klasörde terminal aç:
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
2. Android Studio açılınca Gradle senkronizasyonunun bitmesini bekle.
3. APK için: Build > Build Bundle(s) / APK(s) > Build APK(s)
   Dosya: android/app/build/outputs/apk/debug/app-debug.apk
4. APK'yı telefona gönderip kur (Ayarlar'dan "bilinmeyen kaynaklardan yükleme" izni gerekebilir).
   Doğrudan denemek için telefonu USB ile bağlayıp Android Studio'da Run düğmesine bas.

Play Store için: Build > Generate Signed Bundle (AAB) ile imzalı paket üret.

Oyun kodu: www/index.html (tek dosya). Değişiklik yaptıktan sonra: npx cap sync android

## Bilgisayara program kurmadan APK (GitHub ile, ücretsiz)
1. github.com'da hesap aç ve yeni bir depo (repository) oluştur.
2. Bu klasörün içindekileri (gizli .github klasörü dahil) depoya yükle.
3. Depoda Actions sekmesine gir, "APK Derle" çalışmasının bitmesini bekle (birkaç dakika).
4. Çalışmanın sayfasında Artifacts bölümünden ejderha-avcisi-apk dosyasını indir, zip'i aç, app-debug.apk'yı telefona kur.
