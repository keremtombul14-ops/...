# MECHLAB 3D

Tarayıcı tabanlı mekanik 3B tasarım atölyesi. Three.js ile çalışır.

## Özellikler
- 3B sahnede orbit kamera, ızgara ve eksenler
- Dişli, kremayer, kasnak, krank mili, biyel kolu, piston, rulman, mil, somun, montaj plakası ve blok
- Nesne seçme, taşıma, döndürme, ölçekleme, kopyalama ve silme
- Parametrik düz dişli ayarları (diş sayısı, modül, kalınlık, delik çapı)
- Projeleri tarayıcıda saklama
- STL dışa aktarma
- İsteğe bağlı Firebase Authentication (Google) ve Firestore bulut kaydı

## Çalıştırma
En basit şekilde GitHub Pages veya herhangi bir statik web sunucusu üzerinden `index.html` dosyasını yayınlayın. Three.js ve Firebase modülleri CDN'den yüklendiği için internet bağlantısı gerekir.

## GitHub Pages
1. GitHub deposunda **Settings → Pages** sayfasına girin.
2. **Build and deployment → Source** bölümünde **GitHub Actions** seçin.
3. `.github/workflows/pages.yml` iş akışı ana dala gönderildiğinde siteyi yayınlar.
4. İlk başarılı yayınlamadan sonra Pages ekranındaki site bağlantısını açın.

## Google ile giriş ve bulut kayıt kurulumu
1. [Firebase Console](https://console.firebase.google.com/) üzerinde bir proje oluşturun.
2. Project settings → General → Your apps bölümünden bir **Web app** ekleyin ve Firebase config değerlerini alın.
3. Authentication → Sign-in method kısmında **Google** sağlayıcısını etkinleştirin.
4. Authentication → Settings → Authorized domains kısmına yayınlanan site alan adınızı ekleyin.
5. Firestore Database oluşturun.
6. Uygulamada sağ üstte **Hesap → Google girişini kur** yolunu izleyip Firebase Web config JSON'unu yapıştırın.
7. Firestore kurallarına `firestore.rules` dosyasındaki kuralları uygulayın.

Firebase yapılandırması yalnızca o tarayıcının localStorage alanında tutulur. Firebase Web API anahtarı istemci uygulamalarında görünür bir tanımlayıcıdır; asıl erişim kontrolü Authentication ve Firestore Security Rules ile yapılmalıdır. Admin/service-account anahtarlarını asla tarayıcıya koymayın.

## Firestore veri modeli
- `users/{uid}`: profil bilgileri
- `users/{uid}/projects/{projectId}`: kullanıcıya ait projeler

## Modelleme doğruluğu
Bu sürüm bir tasarım prototipidir. Dişli geometrisi görselleştirme amaçlıdır; imalat, yük hesabı, temas analizi, tolerans, malzeme seçimi veya güvenlik doğrulaması yapmaz. Gerçek makine tasarımında mühendislik doğrulaması gerekir.

## Kontroller
- Sol tık: parça seç
- Boş alana sol tık: seçimi kaldır
- Fareyle sürükle: kamerayı döndür
- Tekerlek: yakınlaştır/uzaklaştır
- G: taşı, R: döndür, S: ölçekle
- Delete: seçili parçayı sil
