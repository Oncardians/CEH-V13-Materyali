# Güvenlik Politikaları (Security Policies)

* Bilgi güvencesini (**information assurance**) sağlamak için sistemin sahip olması gereken kurallar ve gereksinimlerdir.
* Çalışanlar için kurumsal düzeninizle ilgili her şeyi tanımlar.
* **Şunları İçeren Yazılı Belgelerdir:**
  * İzin verilen donanım ve yazılımların listesi (**Lists of allowed hardware and software**)
  * İlgili politika ve prosedürlerin bulunduğu konumlar (**Locations for related policies and procedures**)
  * İstisnalar, yani muafiyet kuralları (**Exceptions / exemption rules**)
  * Uyumsuzluk durumunda uygulanacak yaptırımlar (**Sanctions for noncompliance** – örneğin disiplin işlemleri, cezalandırma veya işten çıkarma)

---

## Politika Türleri (Types)

* **Teknik Politikalar (Technical Policies):** Sistem yapılandırmasını (**system configuration**) tanımlar.
* **İdari Politikalar (Administrative Policies):** Çalışanların davranışlarını (**behavior of employees**) tanımlar.
  * Riskleri azaltır ve maliyetli olayların gerçekleşmesini önler.
  * **Örnek:** İyi bir politika örneği, dağıtılan ve inkar edilemeyen (imzalanmış) Gizlilik Sözleşmesidir (**NDA** - Non-Disclosure Agreement).

---

## Risk Toleransına Göre Politika Türleri (Policy Types for Risk Tolerance)

* 📝 **En esnekten (en izin vericiden) en katıya doğru sıralama:**
  1. **Serbest (Promiscuous):** Hiçbir kısıtlama yoktur.
  2. **İzin Verici (Permissive):** Zararlı olduğu bilinen şeyler engellenir.
  3. **Tedbirli / İhtiyatlı (Prudent):** Kısıtlayıcıdır.
  4. **Paranoyak (Paranoid):** En yüksek düzeyde kısıtlamalar uygulanır.

### 1. Serbest Politika (Promiscuous Policy)
* Sistem kaynakları üzerinde hiçbir kısıtlama yoktur; kullanıcılar istediklerini yapabilir.
* 💡 **Önemli İpucu:** Yalnızca, aksi takdirde politikaların yavaşlatacağı, kendini kanıtlamış bir geçmişe sahip, son derece eğitimli ve bilgili kişilerden oluşan bir ekip birlikte çalışırken uygundur.

### 2. İzin Verici Politika (Permissive Policy)
* Başlangıçta tamamen açıktır ve her şeye izin verir.
* Bir şeyin kötü amaçlı (**malicious**) olduğu tespit edildiğinde veya bilindiğinde o eylem/trafik engellenir.

### 3. Tedbirli / İhtiyatlı Politika (Prudent Policy)
* Maksimum düzeyde güvenlik sağlar.
* Yalnızca güvenli olduğu bilinen şeylere izin verir (**Allows only safe stuff**).
* Çok kısıtlayıcıdır ve sistemdeki birçok özellik/erişim kilitlidir.

### 4. Paranoyak Politika (Paranoid Policy)
* En ufak bir risk bile almaya değmeyecek kadar yüksek öneme sahip veriler için uygulanır (örneğin vatandaşlara ait kritik devlet verileri).
* **Örnek:** Erişimin yalnızca polis karakolundan yapılabilmesi, erişim öncesinde neden erişildiğine dair gerekçe sunulması zorunluluğu ve hayati (**lethal**) verilerin korunması.
* 🤗 **Gerçek Hayat Örneği:** Linux güvenlik duvarında (**firewall**) buna eşdeğer olan **`panic`** adlı bir komut vardır; çalıştırıldığında tüm ağ trafiğini anında keser (**Drops all traffic**).

---

## Alt Politikalar (Sub-policies)

* *Not: Politika türleri yalnızca aşağıda listelenenlerle sınırlı değildir.*

### 1. Parola Politikası (Password Policy)
* Mevcut kaynaklarda güçlü parola koruması kullanımına yönelik kılavuzlardır.
* **Örnekler:**
  * En az 8 karakter uzunluğunda olması.
  * Büyük/küçük harf, rakam ve semboller içermesi zorunluluğu.

### 2. Kullanıcı Hesabı Politikası (User Account Policy)
* 📝 Kullanıcı hesaplarının oluşturulma sürecini, yetkilerini, haklarını ve sorumluluklarını tanımlar.
* **Örnekler:**
  * Kullanıcıları gruplara ayırmak ve bu grupların neleri yapabileceğine karar vermek.
  * Hesap oluşturma sırasında hangi adımların izlenmesi gerektiğini belirlemek.

### 3. Bilgi Koruma Politikası (Information Protection Policy)
* 📝 Hassas bilgilerin işlenmesi, depolanması ve iletilmesi konusunda kullanıcılara yönelik kılavuzlardır.
* **Temel Hedef:** Bilginin yetkisiz değiştirilmeye veya ifşa edilmeye karşı uygun şekilde korunmasını sağlamaktır.
* **Örnekler:**
  * Bilgiye hassasiyet (gizlilik) seviyesi atamak.
  * Bilgiye kimin erişebileceğini belirlemek.
  * Bilginin nasıl depolanacağını ve iletileceğini tanımlamak.
  * Bilginin depolama medyasından nasıl kalıcı olarak silineceğini (imha edileceğini) açıklamak.

### 4. Özel Erişim Politikası (Special Access Policy)
* Belirli kişiler ve hizmetler için özel senaryolara yönelik hazırlanan özel kurallardır.
* Sistem kaynaklarına özel erişim izni verilmesinin hüküm ve koşullarını tanımlar.

### 5. E-posta Güvenliği Politikası (Email Security Policy)
* Kurumsal e-postaların doğru ve güvenli kullanımını düzenler.
* **Örnekler:**
  * Doğru dijital imzayı doğrulamak.
  * Şüpheli bağlantılara asla tıklamamak (çünkü kurum içi resmi süreçlerde bu tür linklerin gönderilmeyeceğini bilmek).

### 6. Kabul Edilebilir Kullanım Politikası (Acceptable Use Policy - AUP)
* Hizmet Şartları (**Terms of Service**) veya Kullanım Koşulları (**Terms of Use**) ile aynı işlevi görür.
* 📝 İnternetin ve kurumsal kaynakların kabul edilebilir ve kabul edilemez kullanım sınırlarının tanımıdır.
* Bir kullanıcının ağa veya internete bağlıyken sergilemesi gereken davranış kurallarını (**code of conduct**) belirler.
* **Örnekler:**
  * İnternet servis sağlayıcılarının (**ISP**) "sınırsız bant genişliği" sunup sözleşmede "adil kullanım" (**fair use**) şartı koyması (örneğin maksimum bant genişliği kapasitesinin %50'sini aşmamak).
  * Ağda port taraması (**port scanning**) veya güvenlik taraması yapılmasını yasaklamak.
  * Parolaları asla başkalarıyla paylaşmamak.

### 7. Erişim Kontrolü Politikası (Access Control Policy)
* 📝 Korunan kaynakları ve bu kaynaklara erişimi denetleyen kuralları düzenler.
* **Kimin neye erişebileceği (İnsanlar ↔ Hizmetler):**
  * Örneğin en üst kattaki yönlendiricilere (**routers**) ve anahtarlara (**switches**) erişimin sınırlandırılması.
  * Örneğin birinin ağ trafiğini dinleyebilecek bir **Raspberry Pi** cihazı bağlamasını önlemek için elektrik prizlerinin yerleşiminin düzenlenmesi.
* **Neyin neye erişebileceği (Hizmetler ↔ Hizmetler):** Mikroservisler veya uygulamalar arası iletişim izinleri.

### 8. Uzaktan Erişim Politikası (Remote Access Policy)
* 📝 İç ağa uzaktan bağlanmanın kabul edilebilir yöntemlerini tanımlar; hem **kimin** hem de **neyin** bağlanacağını kapsar.
* **Örnekler:** VPN kullanımını zorunlu kılmak, güçlü parola cümleleri (**strong passphrases**) istemek, tedarikçi (**vendor**) erişimlerini tanımlamak ve tüm uzaktan bağlantıları izlemeye tabi tutmak.

### 9. Güvenlik Duvarı Yönetim Politikası (Firewall Management Policy)
* Bir kurumdaki güvenlik duvarlarına (**firewalls**) erişimi, yönetimi ve izlenmesini düzenler.
* *Temel Sorular:* Kim izleyecek? Nasıl izlenecek? Hangi tür güvenlik duvarı kullanılacak?

### 10. Ağ Bağlantı Politikası (Network Connection Policy)
* Ağa kimlerin yeni kaynaklar kurabileceğini, yeni cihaz kurulumlarını kimin onaylayacağını ve ağ değişikliklerinin nasıl belgeleneceğini tanımlar.
* Hem çalışanı hem de şirketi korur (örneğin ofis dışından çalışırken her zaman **VPN** kullanma zorunluluğu).

### 11. Ağ Güvenliği Politikası (Network Security Policy)
* 📝 Bilgisayar ağına erişim kurallarını ana hatlarıyla belirler ve politikaların nasıl uygulanacağını saptar.
* **Kapsadığı Alanlar:** Veri erişimi, web'de gezinme alışkanlıkları, parola ve şifreleme kullanımı, e-posta eklentileri (**email attachments**).

### 12. Şifreleme Politikası (Encryption Policy)
* Hangi şifreleme yöntemlerinin kullanılacağını dikte eder.
* **Temel Hedef:** Zayıf ve güncelliğini yitirmiş (**obsolete**) algoritmalardan kaçınmaktır; herkesin aynı standart algoritmayı kullanması yönetimi kolaylaştırır.
* Bulut sağlayıcıları (**cloud providers**) ve internet servis sağlayıcıları (**ISP**) tarafından yaygın olarak kullanılır.

### 13. Kimlik Doğrulama Politikası (Authentication Policy)
* Belirli koşullar altında kimlik doğrulama yapılabilme yeteneğini sınırlandırır.
* **Örnek:** Kafe veya halka açık kablosuz ağlardan (**coffee shop wireless**) doğrudan erişime izin vermemek; yalnızca **VPN** üzerinden ve çok faktörlü kimlik doğrulama (**MFA**) kullanarak erişime izin vermek.

---

## Politika Uygulama Süreci (Implementation)

### Uygulama Adımları (Steps)
1. Risk değerlendirmesi gerçekleştirmek (**Perform a risk assessment**).
2. Standart kılavuzlardan yararlanmak (**Utilize standard guidelines**).
3. Üst yönetimi sürece dahil etmek (**Include senior management**).
4. Yaptırımları tanımlamak (**Define sanctions**).
5. Politikanın nihai sürümünü dağıtmak (**Distribute the final version**).
6. Çalışanların politikayı okuduğundan emin olmak (**Ensure that employees have read the policy**).
7. Politikaları yürürlüğe koymak ve uygulatmak (**Enforce policies**).
8. Çalışanları eğitmek ve bilinçlendirmek (**Educate and train employees**).
9. Politikayı düzenli olarak gözden geçirmek ve güncellemek (**Review and update the policy**).

### İnsan Kaynakları Departmanının Sorumlulukları (Human Resource Department Responsibilities)
* Şirketin güvenlik politikalarında tanımlanan uygulamalar konusunda çalışanları eğitmek (**educate and train employees**).
* Politikaların uygulanmasını izlemek ve takip etmek (**monitor the implementation**).
* Uyumsuzluk durumunda cezaları ve yaptırımları uygulamak (**enforce penalties**).

---

## Yukarıdan Aşağıya ve Aşağıdan Yukarıya Yaklaşım (Top-down vs Bottom-up)

### Yukarıdan Aşağıya Yaklaşım (Top-down)
* Kurum genelinde güvenlik uygulamalarını başlatmak ve hayata geçirmek için **üst yönetimin** bir çerçeve oluşturmasıyla başlar.
* Kurumdaki tüm çalışanların politikaları desteklemesini ve bunlara uymasını sağlamanın **en önemli ve en etkili yoludur**.

### Aşağıdan Yukarıya Yaklaşım (Bottom-up)
* Sistem yöneticilerinin (**system administrators**) ve güvenlik personelinin, üst yönetimin desteği ve yaptırım gücü olmadan kendi başlarına bir güvenlik programı oluşturmaya çalışmasıyla ortaya çıkar (başarı şansı çok daha düşüktür).
