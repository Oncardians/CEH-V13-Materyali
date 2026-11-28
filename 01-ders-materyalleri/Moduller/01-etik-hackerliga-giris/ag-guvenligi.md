# Ağ Güvenliği (Network Security)

## Ağ Güvenliği Kontrolleri (Network Security Controls)
![Information Security](/Gorseller/028_network_security.jpg)

* Şunları içerir: Erişim kontrolü (**Access control**), Kimlik tanımlama (**Identification**), Kimlik doğrulama (**Authentication**), Yetkilendirme (**Authorization**), Hesap verebilirlik / Kayıt tutma (**Accounting**), Kriptografi (**Cryptography**) ve Güvenlik Politikası (**Security Policy**).

---

## Erişim Kontrolü (Access Control)

* Bir sistem veya ağ üzerinde kimin neye erişebileceğini belirleyen kısıtlamalardır.
* **Fiziksel Erişim Kontrolü (Physical Access Control):** Fiziksel konumlara ve binalara erişimi kısıtlar.
* **Mantıksal Erişim Kontrolü (Logical Access Control):** Ağlara ve bilgilere erişimi kısıtlar.

### Temel Terminoloji (Terminology)
* **Özne (Subject):** Kimin eriştiğidir; nesnelere erişen kullanıcı veya işlemdir (**process**).
* **Nesne (Object):** Neye erişildiğidir; üzerine kısıtlama konulan kaynaklardır (dosya, veritabanı, sunucu vb.).
* **İşlem (Operation):** Fiildir; öznenin nesne üzerinde gerçekleştirdiği eylemdir (okuma, yazma, çalıştırma vb.).
* **Referans Monitörü (Reference Monitor):** Bir öznenin nesne üzerinde hangi eylemleri gerçekleştirebileceğini tanımlayan kuralları uygulayan bileşendir.

### Erişim Kontrolü Süreçleri (IAAA)
1. **Kimlik Tanımlama (Identification):** Herhangi bir sistemdeki benzersiz kimliktir; kimlik bilgilerinizi (**credentials**) ifade eder (örneğin sosyal güvenlik numarası/TCKN, kullanıcı adı ve parola).
2. **Kimlik Doğrulama (Authentication):** Kimlik bilgilerinizi kullanarak sisteme erişim izni almanızdır (kim olduğunuzun kanıtlanması).
3. **Yetkilendirme (Authorization):** Neye erişebileceğiniz, nereye gidebileceğiniz veya belirli bir alana giriş yapıp yapamayacağınız gibi izinlerin kapsamıdır.
4. **Hesap Verebilirlik / Kayıt Tutma (Accounting):** Gerçekleştirilen tüm eylemlerin ve nelerin yapıldığının kaydının (**logging**) tutulması sürecidir.

---

## Ağ Güvenliği Bölümlemesi (Network Security Zoning)
![Information Security](/Gorseller/029_network_security.jpg)

* Ağların verimli bir şekilde yönetilebilmesi için gruplandırılmasıdır.
* Her ağda, güvenlik duvarı (**firewall**) gibi davranan ve trafiği kontrol eden yazılımlara sahip fiziksel yönlendiriciler (**routers**) bulunur. Ancak her ağı tek tek yönetmek zor olduğundan, benzer ağları bölgeler (**zones**) halinde gruplayıp kuralları o bölgeye uygulamak en iyi yöntemdir.

### Güvenlik Bölgesi (Security Zone)
* Aynı kuralları uygulamak amacıyla işlevsellik gibi ortak özelliklere göre gruplandırılmış benzer kişiler veya sistemler topluluğudur.
* **Özellikleri Şunları İçerir:**
  * **Ağ trafiğine yönelik aktif güvenlik politikaları:** Örneğin *"sekreterler Twitter'a erişemez"* politikasını uygulamak için kendi güvenlik bölgelerindeki firewall kuralı üzerinden ilgili siteler engellenebilir.
  * **Kötü amaçlı trafiğin tespiti ve engellenmesi:** Güvenlik yazılımlarının neyin zararlı olup olmadığını aktif olarak taraması, etiketlemesi ve kötü amaçlı trafiği durdurması gerekir.
  * **Bilinen IP adresleri ve adres kümeleri listesi:** Cihazın IP adresi ile ağ arayüzünün (**interface**) IP adresi farklı kavramlardır.
  * **Bölge arayüzlerinin (zone interfaces) listesi:** Bir cihaz veya arayüz birden fazla IP adresine sahip olabilir (örneğin kablolu bağlantı için bir arayüz, veritabanına bağlanmak için başka bir arayüz kullanılabilir).
  * **Bakım Arayüzü (Maintenance Interface):** Sorunları gidermek için son çare olarak kullanılan arayüzdür. Genellikle bu arayüzlerde güvenlik sınırları veya korumalar bulunmaz; bu nedenle **mutlaka fiziksel güvenlik** ile korunmalıdır *(örneğin birinin kalın montuyla soğuk sunucu odasına girip dizüstü bilgisayarını bakım arayüzüne bağlayarak müdahale etmesi gibi)*.

### Güvenlik Bölgesi Örnekleri (Zone Examples)
* **İnternet Bölgesi (Internet Zone):** Kurumun sınırları dışında kalan kontrolsüz bölgedir.
* **📝 DMZ Bölgesi (Demilitarized Zone - Arındırılmış Bölge):**
  * Kontrollü bölgedir; dış ağlar (İnternet) ile iç ağlar arasında bir bariyer (tampon bölge) sağlar.
  * Neredeyse her yönlendiricide (**router**) yer alır ve içeri neyin girip çıkabileceğini kontrol etmek için güvenlik duvarları (**firewalls**) kullanır.
* **Üretim Bölgesi (Production Zone):**
  * Kısıtlı bölgedir; gelen (**inbound**) ve giden (**outbound**) trafiği filtrelemek için güvenlik duvarları kullanılır. Kontrolsüz ağlardan gelen erişimler sıkı bir şekilde denetlenir.
* **İntranet Bölgesi (Intranet Zone):**
  * Daha az kısıtlamanın bulunduğu kontrollü iç ağ bölgesidir.
* **Yönetim Bölgesi (Management Zone):**
  * Katı politikaların uygulandığı ve erişimin yalnızca çok az sayıda yetkili kullanıcıyla sınırlandırıldığı yüksek güvenlikli bölgedir.
