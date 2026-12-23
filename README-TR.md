# AquaTrack Android APK

Bu paket, mevcut AquaTrack web uygulamasini Android uygulamasi olarak calistirir. Su kayitlari ve profil bilgileri cihazdaki uygulama verisinde saklanir.

## APK'yi olusturma

1. Bu klasorun icindeki tum dosyalari GitHub'daki `arda139/aquaTrack` deposunun `main` dalina yukleyin. `.github` klasorunun da yuklendiginden emin olun.
2. GitHub deposunda **Actions** sekmesini acin.
3. **Build AquaTrack APK** is akisinin tamamlanmasini bekleyin.
4. Tamamlanan calistirmada **Artifacts** bolumunden `AquaTrack-Android-APK` dosyasini indirin.
5. ZIP dosyasini telefonda cikartin. Icinden `app-debug.apk` dosyasini acarak kurulumu tamamlayin.

Ilk APK test/kurulum icin imzalanmis debug paketidir; Play Store yayini icin kullanilan imzali surum degildir.

## Proje

- Paket adi: `com.aquatrack.app`
- Minimum Android: 6.0 (API 23)
- Uygulama surumu: 1.0
- Derleme: GitHub Actions + Android Gradle Plugin
