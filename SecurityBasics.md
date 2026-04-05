###Güvenlik Temelleri (Security Basics)

##Authentication vs Authorization (Kimlik Doğrulama ve Yetkilendirme)

Bilgi güvenliğinde en temel kavramlardan ikisi authentication (kimlik doğrulama) ve authorization (yetkilendirme) kavramlarıdır. Bu iki terim sıklıkla karıştırılsa da, farklı amaçlara hizmet eder ve sistem güvenliğinin sağlanmasında birlikte çalışırlar.

#Authentication (Kimlik Doğrulama)

Authentication, bir kullanıcının gerçekten iddia ettiği kişi olup olmadığını doğrulama sürecidir. Yani sistem şu soruya cevap arar:

“Sen kimsin?”

Kimlik doğrulama işlemi genellikle aşağıdaki yöntemlerle yapılır:

Bilgiye dayalı doğrulama (Something you know):
Şifre (password), PIN kodu
Sahip olunan şeye dayalı doğrulama (Something you have):
Telefon, akıllı kart, güvenlik anahtarı
Biyometrik doğrulama (Something you are):
Parmak izi, yüz tanıma, retina taraması
Örnek:

Bir kullanıcı bir web sitesine giriş yaparken kullanıcı adı ve şifre giriyorsa, bu işlem authentication sürecidir.

#Authorization (Yetkilendirme)

Authorization, kimliği doğrulanmış bir kullanıcının hangi kaynaklara erişebileceğini ve neler yapabileceğini belirleme sürecidir. Yani sistem şu soruya cevap verir:

“Ne yapmana izin var?”

Yetkilendirme genellikle aşağıdaki unsurlara göre belirlenir:

Kullanıcı rolleri (admin, kullanıcı, misafir)
Erişim seviyeleri
İzin politikaları
Örnek:

Bir kullanıcı sisteme giriş yaptıktan sonra:

Dosya silebiliyorsa → yetkisi vardır
Sadece görüntüleyebiliyorsa → sınırlı yetkisi vardır

Bu durum authorization ile ilgilidir.

#Birlikte Çalışma Şekli

Authentication ve authorization genellikle birlikte çalışır:

Kullanıcı önce kimliğini doğrular (authentication)
Daha sonra sistem kullanıcının yetkilerini kontrol eder (authorization)

Eğer kimlik doğrulama başarısız olursa, yetkilendirme aşamasına geçilmez.

#Gerçek Hayattan Örnek

Bir havaalanı senaryosu üzerinden açıklayabiliriz:

Kimlik kontrolü (pasaport kontrolü) → Authentication
Uçağa binme izni (bilet ve koltuk kontrolü) → Authorization


##JWT ve OAuth Mantığı

Modern web uygulamalarında güvenli kimlik doğrulama ve yetkilendirme için çeşitli teknolojiler kullanılmaktadır. Bunların en yaygın olanları JWT (JSON Web Token) ve OAuth (Open Authorization) mekanizmalarıdır. Bu iki yapı çoğu zaman birlikte kullanılır, ancak amaçları ve çalışma prensipleri farklıdır.

#JWT (JSON Web Token)

JWT, kullanıcı bilgilerini güvenli bir şekilde taşımak için kullanılan token (jeton) tabanlı bir kimlik doğrulama yöntemidir. Özellikle stateless (sunucu tarafında oturum tutulmayan) sistemlerde tercih edilir.

JWT’nin Yapısı

Bir JWT üç ana bölümden oluşur:

Header (Başlık):
Kullanılan algoritma ve token tipi bilgisi içerir.
Payload (Veri):
Kullanıcıya ait bilgiler (kullanıcı ID, rol vb.) burada bulunur.
Signature (İmza):
Token’ın değiştirilmediğini doğrulamak için oluşturulan dijital imzadır.

Bu üç bölüm nokta (.) ile ayrılır:

Header.Payload.Signature
JWT Nasıl Çalışır?
Kullanıcı giriş yapar (username & password)
Sunucu bilgileri doğrular
Sunucu bir JWT oluşturur ve kullanıcıya gönderir
Kullanıcı her istekte bu token’ı gönderir
Sunucu token’ı doğrular ve isteğe izin verir
JWT Avantajları
Sunucuda oturum saklamaya gerek yoktur (stateless)
Hızlı ve ölçeklenebilir
Mikroservis mimarilerinde kullanışlı
Dezavantajları
Token ele geçirilirse güvenlik riski oluşur
Token süresi dolana kadar geçerlidir (iptal zor olabilir)

#OAuth (Open Authorization)

OAuth, kullanıcıların şifrelerini paylaşmadan üçüncü parti uygulamalara erişim izni vermesini sağlayan bir yetkilendirme protokolüdür.

Yani OAuth şu soruya cevap verir:

“Başka bir uygulama, benim adıma neye erişebilir?”

OAuth Nasıl Çalışır?

Örnek: “Google ile giriş yap” sistemi

Kullanıcı bir uygulamada “Google ile giriş yap” seçeneğine tıklar
Kullanıcı Google giriş sayfasına yönlendirilir
Kullanıcı giriş yapar ve izin verir
Uygulama bir access token alır
Bu token ile kullanıcı bilgilerine erişilir
OAuth Bileşenleri
Resource Owner: Kullanıcı
Client: Uygulama (örneğin bir web sitesi)
Authorization Server: Kimlik doğrulama yapan sunucu
Resource Server: Verilerin bulunduğu sunucu
OAuth Avantajları
Şifre paylaşımı yapılmaz
Güvenli ve standart bir protokoldür
Büyük platformlarla entegrasyonu kolaydır

#JWT ve OAuth Arasındaki İlişki

JWT ve OAuth farklı kavramlardır ancak çoğu zaman birlikte kullanılır:

OAuth → Yetkilendirme sağlar
JWT → Kimlik doğrulama ve veri taşıma için kullanılır

OAuth sürecinde alınan access token, çoğu zaman JWT formatında olabilir.

##SQL Injection ve XSS Nedir?

Web uygulamalarında en yaygın ve tehlikeli güvenlik açıklarından ikisi SQL Injection ve XSS (Cross-Site Scripting) saldırılarıdır. Bu saldırılar, kullanıcıdan alınan verilerin yeterince kontrol edilmemesi sonucu ortaya çıkar.

#SQL Injection

Tanım

SQL Injection, saldırganın bir uygulamanın veritabanına gönderdiği sorgulara kötü amaçlı SQL kodları ekleyerek sistemi manipüle etmesi saldırısıdır.

SQL Injection Türleri
Classic (In-band): Sonuçlar doğrudan görülür
Blind SQL Injection: Sonuçlar dolaylı olarak anlaşılır
Time-based: Sunucunun yanıt süresine göre veri çıkarılır
Etkileri
Veritabanındaki bilgilerin çalınması
Kullanıcı hesaplarının ele geçirilmesi
Verilerin silinmesi veya değiştirilmesi
Sistemin tamamen kontrol altına alınması
Önleme Yöntemleri
Parametrik sorgular (Prepared Statements) kullanmak
Kullanıcı girdisini doğrulamak (input validation)
ORM (Object Relational Mapping) kullanmak
Veritabanı yetkilerini sınırlamak

#XSS (Cross-Site Scripting)
Tanım

XSS, saldırganın bir web sitesine zararlı JavaScript kodları enjekte ederek diğer kullanıcıların tarayıcısında çalıştırması saldırısıdır.

Yani sistem şu hatayı yapar:

Kullanıcıdan gelen içeriği filtrelemeden sayfada göstermek

XSS Türleri:

Stored XSS (Kalıcı):
Zararlı kod veritabanına kaydedilir ve herkese gösterilir
Reflected XSS:
Kod URL veya form üzerinden gelir ve anlık çalışır
DOM-based XSS:
Tarayıcı tarafında (JavaScript ile) gerçekleşir

Etkileri:

Kullanıcı çerezlerinin (cookies) çalınması
Hesap ele geçirme (session hijacking)
Sahte sayfalar gösterme
Kullanıcı adına işlem yapma

Önleme Yöntemleri:

Kullanıcı girdisini filtrelemek ve temizlemek
HTML escape işlemi yapmak
Content Security Policy (CSP) kullanmak
Güvenli frameworkler tercih etmek