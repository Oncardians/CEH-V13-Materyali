# Kimlik ve Erişim Yönetimi (Identity and Access Management - IAM)

* Doğru kullanıcıların, doğru kaynaklara, doğru zamanda erişebilmesini sağlar.
* Kurumlar tarafından kullanılan en iyi uygulamalar (**best-practices**) çerçevesidir.
* **Ana Modüller (Main Modules):**
  * **Erişim Yönetimi Modülü (Access Management Module):** Kimlik doğrulama (**Authentication**) ve Yetkilendirme (**Authorization**).
  * **Kimlik Yönetimi Modülü (Identity Management Module):** Kullanıcıların ve kurumsal dizin hizmeti (**enterprise directory service**) bileşenlerinin yönetimi.

---

## IAM Bileşenleri (IAM Components)

### Erişim Yönetimi (Access Management)
* Kimlik doğrulama (**Authentication**)
* Oturum yönetimi (**Session Management**)
* Parola hizmeti (**Password Service**)

### Tek Oturum Açma (Single Sign-On - SSO)
* 📝 Tek bir giriş kimlik bilgisi setinin (**one set of login credentials**) birden fazla uygulamaya erişmek için kullanılmasına olanak tanır.
* Merkezi oturum ve kullanıcı kimlik doğrulama hizmetidir.
* **Avantajları:**
  * Yönetim kolaylığı sağlar.
  * Kullanıcıların birçok parola yerine tek bir parolayı hatırlaması gibi faydalar sunar.
  * Kullanıcı kimlik doğrulama sorunlarının çoğu merkezi SSO noktasından çözülebilir.

---

## Çok Faktörlü Kimlik Doğrulama (Multi-Factor Authentication - MFA)

* Kullanıcının bir kaynağa erişim elde etmek için **iki veya daha fazla** doğrulama faktörü sunmasını gerektiren kimlik doğrulama yöntemidir.
* **İki Faktörlü Kimlik Doğrulama (2FA):** İki farklı faktör kullanan bir MFA alt kümesidir.

### 📝 Kimlik Doğrulama Faktörleri (Authentication Factors)

#### 1. Bilgi Faktörü (Knowledge — Kullanıcının bildiği bir şey)
* **Örnek:** Parola (**password**) veya **PIN**.
* **Zafiyeti:** Kullanıcı ekranının kaydedilmesine karşı savunmasızdır *(örneğin PayPal'a yönelik ekran kayıt saldırıları)*.

#### 2. Sahiplik Faktörü (Possession — Kullanıcının sahip olduğu bir şey)
* **Örnek:** Akıllı kartlar (**smart cards**), güvenlik belirteci (**security token**).
* **Zafiyeti:** Klonlanmaya veya kopyalanmaya karşı savunmasızdır.

#### 3. Biyometrik / Doğal Özellik Faktörü (Inherence — Kullanıcının kendisi olan bir şey)
* **Örnekler:**
  * **Fiziksel biyometri:** Parmak izi (**fingerprint**), yüz, ses, iris ve retina tanıma.
  * **Davranışsal biyometri (Behavioral):** Tuş vuruşu dinamikleri (**keystroke dynamics**).
* **Retina ve İris Farkı:**
  * **Retina:** Kan damarlarını karşılaştırmak için göze yakın mesafeden müdahaleci bir ışık gönderir (**intrusive close light**).
  * **İris:** Bir kamera kullanarak gözdeki iris yapılarının haritasını çıkarır.
* **Zafiyeti:** Kullanıcıların manuel olarak yönlendirilmesine / kandırılmasına karşı savunmasızdır *(örneğin Apple cihazlarını hedef alan sahte Touch ID dolandırıcılıkları)*.

#### 4. Konum Faktörü (Location — Kullanıcının bulunduğu yer)
* **Örnek:** Bağlı olunan ağa veya bilinen ülkeye göre doğrulama.
* **Zafiyeti:** Vekil sunuculara (**proxies**) veya VPN kullanımına karşı savunmasızdır.

---

## Tek Kullanımlık Parola (One-Time Password - OTP)

* Yalnızca **bir kez** kullanılan ve yalnızca **sınırlı bir süre** için geçerli olan paroladır.
* Birinin parolaya erişmesi durumuna karşı koruma sağladığı için güçlü parola doğrulaması sunar.
* Genellikle **VPN** bağlantılarında ve çevrimiçi internet bankacılığı sistemlerinde kimlik doğrulama sırasında kullanılır.

### OTP Belirteci (OTP Token)
* Tek kullanımlık parolalar üretmek için kullanılan araçtır.
* Fiziksel bir donanım cihazı olabileceği gibi bilgisayara veya telefona kurulan bir yazılım belirteci (**software token**) de olabilir.
* Kimlik doğrulama sunucusu, kodu doğrulayabilmek için belirteç ile **aynı algoritmayı** kullanır.

### 📝 Belirteç Türleri (Token Types)

#### 1. Senkron Belirteçler (Synchronous Tokens)
* **Saat Tabanlı Belirteçler (Clock-based / Time-based Tokens):**
  * Belirteçler, kimlik doğrulama sunucusu ile aynı saat yapılandırmasına sahiptir.
  * Her ikisi de zamanı ve paylaşılan bir gizli anahtarı (**shared secret key**) temel alan algoritmalar kullanır.
* **Sayaç Tabanlı Belirteçler (Counter-based Tokens):**
  * Hem belirteç hem de kimlik doğrulama sunucusu senkronize bir sayaç tutar.
  * Üretilen kod, sayaç değerinden ve paylaşılan gizli anahtardan oluşur.
  * Sayacı artırmak için kullanıcıdan bir veya daha fazla eylem (örneğin cihazı açmak veya PIN girmek) gerektirir.

#### 2. Asenkron Belirteçler (Asynchronous Tokens)
* Diğer adlarıyla **sorgu-yanıt belirteçleri** (*challenge-response tokens* veya *challenge/response tokens*).
* Sunucu kullanıcıya rastgele bir değer (**challenge**) gönderir ve kullanıcının bunu cihazına girip ürettiği yanıtı göndermesini bekler.
* Tekrarlama saldırılarına (**replay attacks**) karşı tam koruma sağlar.
---

## Yetkilendirme (Authorization)

* **Kural Tabanlı Yetkilendirme (Rule-Based Authorization):** Önceden tanımlanmış kurallara göre erişim izni verilmesi.
* **Öznitelik Tabanlı Yetkilendirme (Attribute-Based Authorization - ABAC):** Kullanıcı, kaynak ve ortam özniteliklerine göre erişim kontrolü.
* **Uzaktan Yetkilendirme (Remote Authorization):** Uzak sunucular veya servisler üzerinden yapılan yetkilendirme.
* **Rol Tabanlı Yetkilendirme (Role-Based Authorization - RBAC):**
  * Sistem erişimini kullanıcının kurumdaki rolüne göre yetkili kullanıcılarla sınırlandırır.

### Erişim Kontrol Modelleri (Access Control Models)

#### 1. Zorunlu Erişim Kontrolü (Mandatory Access Control - MAC)
* Öznenin (**subject**) güvenlik iznine (**clearance**) ve nesnenin (**object**) gizlilik etiketlerine (**labels**) dayalı olarak **işletim sistemi (OS) tarafından zorunlu tutulan** erişim kontrolüdür.
* Verilere hassasiyet etiketleri atar ve kullanıcının güvenlik seviyesini kaynağın etiketiyle eşleştirerek erişimi kontrol eder.
* **Örnek:** Geleneksel Unix sistemlerindeki kullanıcılar, gruplar ve okuma-yazma-çalıştırma (**read-write-execute**) izin yapıları (SELinux vb. zorunlu güvenlik modülleriyle).

#### 2. İsteğe Bağlı Erişim Kontrolü (Discretionary Access Control - DAC)
* Nesnelere erişimi, öznelerin ve/veya ait oldukları grupların kimliğine göre kısıtlar.
* **Veri sahibinin (data owner)** nesne için güvenlik izinlerini kendisinin belirlemesine olanak tanır.
* **Örnek 1:** Unix dosya modu (`chmod`); Kullanıcı (**User**), Grup (**Group**) ve Diğerleri (**Others**) için her birinde 3 bit ile temsil edilen yazma, okuma ve çalıştırma izinleri.
* **Örnek 2:** Windows'ta kendi oluşturduğunuz dosya ve klasörler üzerinde paylaşım ve erişim izinlerini kendiniz ayarlayabilmeniz.

### RBAC, MAC ve DAC Karşılaştırması (RBAC vs MAC vs DAC)

| Erişim Kontrolü (Access Control) | Kullanıcı Hakları (User Rights) | Yaygın Kullanım Alanı (Popular) |
| :--- | :--- | :--- |
| **İsteğe Bağlı (Discretionary - DAC)** | Tam kontrol (**Full control** – veri sahibi belirler) | İşletim sistemi dosya sistemleri (**OS file systems**) |
| **Zorunlu (Mandatory - MAC)** | Kontrol yok; politikalar **root/admin** tarafından önceden tanımlanır | İşletim sistemi dosya sistemleri (**OS file systems**) |
| **Rol Tabanlı Erişim (Role-Based Access - RBAC)** | Kontrol yok; politikalar **root/admin** tarafından rollere göre önceden tanımlanır | Bulut bilişim (**Cloud computing**) |

---

## Kimlik Yönetimi (Identity Management)

* **Kullanıcı Yönetimi (User Management):**
  * Yetkilendirilmiş yönetim (**Delegated administration**)
  * Kullanıcı ve rol yönetimi (**User and Role Management**)
  * Hesap sağlama / yapılandırma (**Provisioning**)
* **Parola Yönetimi (Password Management):**
  * Self-servis parola sıfırlama ve yönetimi (**Self-service**)
* **Uyumluluk Denetimi (Compliance Auditing):**
  * Şirketin güvenlik politikalarına ve yasal düzenlemelere uyumlu olmasını sağlamak amacıyla güvenlik denetimleri gerçekleştirmek.

---

## Kurumsal Dizin Hizmeti (Enterprise Directory Service)

* Diğer tüm IAM bileşenlerinin verilerini aldığı merkezi veri deposudur (**Central repository**).
* **İçerdiği Bileşenler:**
  * Dizin hizmeti (**Directory service** – örneğin Active Directory, LDAP)
  * Veri senkronizasyonu (**Data synchronization**)
  * Üst dizin (**Metadirectory**)
  * Sanal dizin (**Virtual directory**)
