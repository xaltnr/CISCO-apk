# Ağ Teknolojileri Cisco Code

Cisco IOS öğrenimi için hazırlanan, dersler, senaryolar ve interaktif ağ topolojisi laboratuvarı içeren web tabanlı uygulama ve Android kapsayıcısı.

## Özellikler

- Cisco IOS komut ve yapılandırma örnekleri
- Router, switch ve PC ile sanal ağ topolojisi düzenleme
- Kablolama ve cihaz bağlantı denetimleri
- IP adresi, subnet ve ağ hesaplama araçları
- Öğrenme ilerlemesini tarayıcıda saklama
- Android uygulaması içinde yerel WebView çalışma desteği
- Komutları panoya kopyalama desteği

## Proje Yapısı

```text
CISCOAPK/
├── index.html                  # Web uygulaması
└── android/
    ├── app/src/main/
    │   ├── java/.../MainActivity.java
    │   └── AndroidManifest.xml
    ├── build.gradle
    └── settings.gradle
```

## Web Uygulamasını Çalıştırma

Proje klasöründe bağımlılık gerektirmeyen web uygulamasını başlatmak için:

```powershell
cd C:\Users\Emine\OneDrive\Desktop\CISCOAPK
python -m http.server 8080
```

Ardından tarayıcıdan `http://localhost:8080` adresini açın.

## Android Uygulamasını Derleme

Android Studio'da `android` klasörünü açın veya Gradle Wrapper ile proje kökünden çalıştırın:

```powershell
cd C:\Users\Emine\OneDrive\Desktop\CISCOAPK\android
.\gradlew.bat assembleDebug
```

Derlenen APK dosyası:

```text
android/app/build/outputs/apk/debug/app-debug.apk
```

Derleme sırasında `index.html`, Gradle'ın `copyWebApp` göreviyle Android uygulamasının assets dizinine kopyalanır.

## Gereksinimler

- Modern web tarayıcısı
- Android Studio / Android SDK
- JDK 17
- Android 6.0 (API 23) veya üzeri cihaz

## Lisans

Bu proje henüz lisans belirtilmemiştir.
