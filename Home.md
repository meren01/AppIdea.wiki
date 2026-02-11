Tıpçı Date App - Detaylı İş Analizi ve Teknik Dokümantasyon

Tıpçılara Özel Date Uygulaması - Detaylı İş Analizi ve Teknik Dokümantasyon (PBI & Roadmap)
Bu döküman, sağlık sektörüne özel geliştirilecek flört ve sosyalleşme uygulamasının tüm fonksiyonel gereksinimlerini, ekran akışlarını ve backend mantığını içerir. Hedef kitle; Doktorlar, Diş Hekimleri, Hemşireler ve Tıp/Diş Hekimliği Öğrencileridir.

---

BÖLÜM 1: GİRİŞ VE KİMLİK YÖNETİMİ (IAM)
Bu uygulamanın en kritik özelliği "Güven"dir. Tinder veya Bumble'dan farkı, içerideki herkesin gerçekten sağlıkçı olduğunun %100 doğrulanmış olmasıdır.

1.1. Kayıt Ekranı (Sign Up)

Ekran Tasarımı:

• Temiz, beyaz/mavi tonlarında steril bir arayüz.

• Giriş Seçenekleri: "e-Devlet ile Giriş" (Opsiyonel/İleri Faz), "Kurumsal E-posta ile Kayıt (.edu.tr / .gov.tr)", "Telefon Numarası ile Kayıt".

• Uyarı Metni: "Bu platform sadece onaylanmış sağlık çalışanları içindir. Kimlik doğrulaması yapılacaktır."

Backend Mantığı & Kurallar:

• Kısıtlama: Kullanıcı `Register` endpoint'ine istek attığında, status default olarak `UNVERIFIED` (Doğrulanmamış) olarak veritabanına işlenir.

• Middleware: Next.js middleware'i, `UNVERIFIED` statüsündeki kullanıcıların "Keşfet" (Swipe) sayfasına erişmesini engeller. Onları zorunlu olarak "Doğrulama" sayfasına yönlendirir (Redirect).

1.2. Doğrulama Modülü (Verification Flow) - KRİTİK

Ekran Tasarımı:

• Kullanıcıya 3 seçenek sunulur:

  1. Kurumsal E-posta: Üniversite veya hastane maili girme kutusu.

  2. Belge Yükleme: Doktor kimlik kartı, diploma veya çalışma belgesi fotoğrafı yükleme alanı (Drag & Drop).

  3. Tescil No: Diploma Tescil Numarası girme alanı (Sadece doktorlar için).

Backend Mantığı:

• Senaryo A (Kurumsal Mail): Eğer kullanıcı `@hacettepe.edu.tr` veya `@saglik.gov.tr` uzantılı mail girerse, sisteme 6 haneli OTP kodu gönderilir. Kod doğru girilirse statüs `VERIFIED` olur.

• Senaryo B (Belge Yükleme): Kullanıcı fotoğraf yükler.

  • Programcıya Not: Görseli AWS S3 veya Cloudinary'ye yükle. Yüklenen URL'i `VerificationRequest` tablosuna yaz.

  • Admin Paneli: Bu istek Admin paneline düşer. Admin manuel onay verene kadar kullanıcı bekler.

  • İleri Seviye (Faz 2): Google Vision API ile görsel taranır, "Tabip", "Hemşire", "T.C." kelimeleri aranır.

• Senaryo C (Tescil No): Sağlık Bakanlığı veri tabanından (veya scraper ile) numara kontrol edilir.

---

BÖLÜM 2: PROFİL OLUŞTURMA (ONBOARDING)
Doğrulama aşamasını geçen kullanıcı, "Medical Persona"sını oluşturur. Burası standart dating app'lerden ayrılan kısımdır.

2.1. Akademik ve Mesleki Profil

Ekran Tasarımı:

• Unvan Seçimi (Dropdown): Stajyer Dr., İntörn Dr., Pratisyen Dr., Asistan Dr., Uzman Dr., Operatör Dr., Doçent, Profesör, Hemşire, Ebe, Dt. (Diş Hekimi).

• Branş Seçimi: Kardiyoloji, Dahiliye, Genel Cerrahi, Acil Tıp vb. (Search edilebilir dropdown).

• Kurum Bilgisi: Çalıştığı Hastane / Okuduğu Fakülte. (Google Places API ile entegre edilebilir veya manuel giriş).

• Mezuniyet Yılı: Yıl seçimi.

Programcıya Notlar:

• Veritabanında `MedicalProfile` tablosunda `Title` ve `Branch` alanları mutlaka `ENUM` veya ayrı referans tabloları olmalı. Serbest metin (Free text) olmamalıdır; aksi takdirde filtreleme yapılamaz ("Sadece Cerrahları getir" diyemeyiz).

2.2. Kişisel ve Sosyal Profil

Ekran Tasarımı:

• Biyografi: Maksimum 500 karakter.

• Etiketler (Tags): "Nöbet çıkışı kahve", "Kongre partneri", "Tus Çalışma Arkadaşı", "Sadece Ciddi İlişki".

• Fotoğraf Galeri: Min 1, Max 6 fotoğraf.

---

BÖLÜM 3: NÖBET TAKVİMİ SİSTEMİ (UNIQUE VALUE PROPOSITION)
Sağlıkçıların en büyük sorunu zamansızlıktır. Bu modül, kullanıcıların boş zamanlarını eşleştirir.

Ekran Tasarımı:

• Basit bir takvim arayüzü (Ay görünümü).

• Kullanıcı günlere tıklayarak durumunu seçer: "Nöbetçiyim" (Kırmızı), "Boşum" (Yeşil), "Vakada/Ameliyatta" (Sarı).

Backend Mantığı:

• `DutySchedule` tablosu oluşturulmalı: `user_id`, `date`, `status`.

• Eşleşme Algoritması İçin: Eğer User A ve User B birbirini beğendiyse (Match), sistem otomatik olarak ikisinin de "BOŞ" olduğu ilk tarihi hesaplar ve sohbet ekranında öneri olarak sunar: "İkiniz de önümüzdeki Salı boşsunuz! Bir kahveye ne dersiniz?"

---

BÖLÜM 4: KEŞFET VE EŞLEŞME (DISCOVERY)
4.1. Kart Görünümü (Swipe Deck)

Ekran Tasarımı:

• Ekranın %80'ini kaplayan kullanıcı fotoğrafı.

• Fotoğrafın altında: İsim, Yaş, Unvan ve Branş (Örn: "Ahmet, 28 - Asistan Dr., Kardiyoloji").

• Alt kısımda butonlar: Çarpı (Hayır), Kalp (Evet), Stetoskop İkonu (Super Like / "Acil Konsültasyon").

Backend Algoritması (Next.js API):

• Filtreleme:

  • Kullanıcı ayarlardan "Sadece Doktorları Göster" veya "Tüm Sağlık Personelini Göster" diyebilir.

  • Mesafe Filtresi: PostGIS kullanarak koordinat bazlı sorgu.

• Sıralama (Ranking):

  • Aynı hastanedeki kişileri önceliklendir (veya opsiyonel olarak gizle - "İş yerinden kimseyi görmeyeyim" modu).

  • Aktifliği yüksek kullanıcıları öne çıkar.

4.2. Eşleşme (The Match)

Mantık:

• User A -> User B'yi beğendi (Like tablosuna kayıt: `A -> B`).

• User B -> User A'yı beğendiğinde (Like tablosuna kayıt: `B -> A`), sistem bir "Match" tetikler.

• Notification: Push notification gönderilir: "Konsültasyon Başarılı! Bir eşleşmen var."

---

BÖLÜM 5: MESAJLAŞMA (CHAT)
Ekran Tasarımı:

• Whatsapp benzeri arayüz.

• Üst barda kişinin fotoğrafı ve unvanı.

Özellikler:

• Ice Breaker (Buz Kırıcılar): Sohbet hiç başlamadıysa sistem otomatik tıp esprileri önerir: "Bugün nöbet nasıldı?", "TUS nasıl gidiyor?"

• Güvenlik: Fotoğraf gönderme ilk mesajda kapalı olabilir (Tacizi önlemek için).

Teknik Not (Programcı İçin):

• Next.js tek başına realtime (WebSocket) için yeterli olmayabilir. Pusher.js, Socket.io (ayrı bir Node sunucusunda) veya Firebase Realtime Database kullanılmalı. Mesajlar `Messages` tablosunda `sender_id`, `receiver_id`, `content`, `timestamp` olarak tutulmalı.

---

BÖLÜM 6: YÖNETİM PANELİ (ADMIN DASHBOARD)
Backend geliştiricinin, operasyon ekibi için hazırlaması gereken panel.

Fonksiyonlar:

1. Doğrulama Kuyruğu: Yüklenen kimlik/diploma fotoğraflarının listelendiği ekran. "Onayla" veya "Reddet (Sebep Gir)" butonları.

2. Şikayet Yönetimi: Kullanıcıların raporladığı profiller.

3. Metrikler: Günlük kayıt sayısı, Eşleşme oranı, En popüler branşlar.

---

BÖLÜM 7: TEKNİK VE GÜVENLİK GEREKSİNİMLERİ (NFR)
1. KVKK / GDPR Uyumluluğu: Kimlik fotoğrafları `Verification` işlemi bittikten sonra silinmeli veya şifreli (encrypted) saklanmalıdır. Asla public erişime açık S3 bucket'ta durmamalıdır.

2. Performans: Fotoğraflar mutlaka optimize edilmeli (Next.js Image component).

3. Bot Koruması: Rate limiting uygulanmalı.

---

PROGRAMCIYA ÖZET YOL HARİTASI
1. Faz 0: Veritabanı şemasını (Prisma Schema) kur. User, MedicalProfile, Match tablolarını oluştur.

2. Faz 1: Auth (Giriş) ve Verification (Doğrulama) mekanizmasını yaz. "Doğrulanmamış kullanıcıyı içeri alma" kuralını uygula.

3. Faz 2: Profil güncelleme ve fotoğraf yükleme API'larını yaz.

4. Faz 3: Keşfet (GetUsers) algoritmasını yaz (Filtreleme mantığı).

5. Faz 4: Like/Dislike ve Match mantığını kur.

6. Faz 5: Chat altyapısını kur.
