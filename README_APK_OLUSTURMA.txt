İMPARATORLUK ÇAĞI 3D - ANDROID APK DERLEME REHBERİ
====================================================

Bu paket, oyunun tam sürümünü (age_of_empires_rts.html + Online PeerJS eşleşme desteği)
içeren eksiksiz Android WebView projesidir.

NEDEN HAZIR .APK DEĞİL DE PROJE PAKETİ?
Android tarafından kabul edilen ve tıklandığında "Yükle" penceresi açan geçerli bir
.apk dosyası üretebilmek için Android SDK (aapt2, d8, apksigner) ve Gradle derleyicisi
gerekir. Bu çalışma ortamında Android SDK bulunmadığı için doğrudan imzalı .apk ikili
dosyası derlenememektedir.

TELEFONUNA YÜKLEYEBİLECEĞİN .APK DOSYASINI 2 DAKİKADA OLUŞTURMA YOLLARI:

YÖNTEM 1 (En Kolay - Bilgisayarsız / GitHub ile):
1. GitHub'da ücretsiz yeni bir repo aç ve bu ZIP içindeki tüm dosyaları yükle.
2. Repo sayfasında "Actions" sekmesine gir -> "Build Android APK" iş akışını çalıştır.
3. İşlem bitince "Artifacts" bölümünden "ImparatorlukCagi3D-APK" dosyasını indir.
4. İndirdiğin .apk dosyasını telefonuna atıp tıkladığında doğrudan "Yükle" butonu çıkar.

YÖNTEM 2 (Android Studio ile):
1. Bu ZIP dosyasını bir klasöre çıkar.
2. Android Studio ile bu klasörü aç.
3. Üst menüden Build > Build Bundle(s) / APK(s) > Build APK(s) seçeneğine tıkla.
4. Oluşan app-debug.apk dosyasını telefonuna kopyala ve dokunarak kur.

YÖNTEM 3 (APK Derlemeden Doğrudan Telefona Kurma):
- app/src/main/assets/age_of_empires_rts.html dosyasını Netlify Drop veya GitHub Pages'e
  ücretsiz yükle, telefonunun Chrome tarayıcısından açıp "Ana Ekrana Ekle / Uygulamayı Yükle"
  seçeneğine dokun; oyun tam ekran uygulama olarak telefonuna kurulur ve internete bağlanır.
