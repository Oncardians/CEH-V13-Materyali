# Sızma Testi Aşamaları (Penetration Testing Phases)

## 1. Saldırı Öncesi Aşama (Pre-Attack Phase)

* Bu aşama temel olarak **Planlama (Planning)**, **Hazırlık (Preparation)** ve **Keşif (Reconnaissance)** adımlarından oluşur.

---

### Sözleşmeler ve Yasal İzinler (Contracts)

* Etik hackerlar her iki tarafı da yasal olarak korumak amacıyla ancak resmi bir anlaşma imzalandıktan sonra test işlemlerine başlarlar.

#### 1. Gizlilik Sözleşmesi (Non-Disclosure Agreement - NDA)
* Diğer adıyla **NDA** olarak bilinir.
* 📝 Test sırasında elde ettiğiniz bulguları ve müşteri bilgilerini üçüncü taraflarla paylaşmanızı yasaklar (**Prohibits you from sharing your findings**).

#### 2. Sızma Testi Sözleşmesi (Penetration Testing Contract)
* Sızma testi uzmanının ihtiyaç duyduğu tüm bilgileri ve gereksinimleri içermelidir.
* Sızma testi sırasında sistemlerde istenmeyen hasarlar oluşabileceği için, test uzmanının dava edilmemesini veya yargılanmamasını (**won't be sued or prosecuted**) ve saldırı simülasyonunu yasal olarak gerçekleştirebilmesini garanti altına alır.
* 💡 **Önemli İpucu:** Bu sözleşmeleri bir avukatla birlikte gözden geçirmek her zaman iyi bir fikirdir.

#### 3. Angajman Kuralları (Rules of Engagement - ROE)
* Sızma testini gerçekleştirmek için resmi izin veren belgedir.
* 📝 Test uzmanları için bir yol haritasıdır ve **neye izin verilip neye izin verilmediğini** açıkça belirtmelidir.
* **Örnek Kapsam:** Hangi IP adreslerinin test edileceği, hangi sistemlerin (**hosts**) test dışı bırakılacağı, hangi tekniklerin kullanılacağı ve testin hangi zaman aralığında yapılabileceği *(örneğin SQL enjeksiyonu testlerine ve kaba kuvvet/brute force saldırılarına izin verilmesi, ancak hizmet kesintisi yaşanmaması veya ek ağ maliyetleri oluşmaması için DDoS saldırılarının yasaklanması)*.
* 🤗 **Askeri Kökeni:** Ordular tarafından da kullanılır; örneğin ABD ordusunun angajman kuralları gereği, karşı taraf ateş açmadığı sürece askerlerin ateş açmasına izin verilmez.

---

### Müşteri Gereksinimlerini Anlama (Understanding the Client's Requirements)

* Sızma testi uzmanı müşterinin beklenti ve gereksinimlerini eksiksiz kavramalıdır.
* 💡 **Önemli İpucu 1:** Müşterinin kendisinin de ne istediğini tam olarak anladığından emin olun; çünkü bazen müşteriler teknik olarak sizden ne yapmanızı istediklerini tam kavrayamayabilirler. Bu durum hem test uzmanının itibarı hem de müşteri memnuniyeti açısından kritiktir.
* 💡 **Önemli İpucu 2:** Kontrol listeleri (**checklists**) oluşturun, önerilerde bulunun ve ucu açık hiçbir nokta (**loose ends**) kalmadığından emin olun.
* Test başlamadan önce her şeyi netleştirmek en iyisidir; çünkü test sırasında kapsamda bir değişiklik yapmak teslim tarihini geciktirir ve müşteri için maliyeti artırır.

---

### Kapsamı Tanımlama (Defining the Scope)

* Gereksinimlerin karşılanmasını ve hedeflere ulaşılmasını sağlar.
* **Öncelikle Hedefler Belirlenmelidir (Objectives):**
  * **Teslimatlar (Deliverables):** Farklı ara raporlar ve tüm sonuçların yer aldığı, belgelendiği nihai rapor (**final report**).
  * **İşlevsellik (Functionality):** Sızma testi yapılan sistemin amaçlandığı gibi çalışıp çalışmadığının doğrulanması.
  * **Teknik Yapı (Technical Structure):** Tüm projenin mimari tasarımı.
  * **Veri Tanımı (Data Definition):** Test edilecek veri türleri ve sınırları.
* **Test Edilecek Sistem Alanlarını / Bölümlerini Tanımlar:**
  * **Ağ Güvenliği (Network Security):** Örneğin yönlendiricilerin (**routers**) hatalı yapılandırmalar ve güncel olmayan işletim sistemleri açısından kontrol edilmesi.
  * **Sistem Yazılımı Güvenliği (System Software Security)**
  * **İstemci Tarafı Uygulama Güvenliği (Client-Side Application Security)**
  * **İstemci-Sunucu İletişim Güvenliği (Client-Side to Server-Side Communication Security)**
  * **Sunucu Tarafı Uygulama Güvenliği (Server-Side Application Security)**
  * **Belge Güvenliği (Document Security)**
  * **Fiziksel Güvenlik (Physical Security):** Örneğin insanların binada nasıl takip edildiği, erişimin nasıl verildiği ve kontrol edildiği, erişim politikalarının nasıl uygulandığı.
  * **Uygulama İletişim Güvenliği (Application Communication Security)**
  * **Çöp Karıştırma (Dumpster Diving)**
  * **İçerideki Kişiler / Çalışanlar (Insiders)**
  * **Sabotaj ve Davetsiz Misafir Karmaşası (Sabotage / Intruder Confusion)**
  * **Saldırı Tespiti (Intrusion Detection)**
  * **Saldırı Müdahalesi (Intrusion Response)**
  * **Sosyal Mühendislik (Social Engineering)**

---

### Bilgi Toplama (Information Gathering)

* **Temel Hedef:** Hedef hakkında mümkün olduğunca fazla bilgi toplamaktır.
* Toplanan bilgiler, hedefin ağ haritasını çıkarmak ve saldırıyı planlamak için kullanılır. *(Ayrıca bkz. [Hackleme Aşamaları - Keşif](./hackleme-asamalari.md) ve [Ayak İzine Genel Bakış](../02-ayak-izi-ve-kesif/ayak-izine-genel-bakis.md))*
* **Toplanabilecek Bilgi Türleri:**
  * **Fiziksel ve Mantıksal Konumlar (Physical and Logical Locations):** Örneğin sunucuların bulunduğu yerler.
  * **Analog Bağlantılar (Analog Connections):** Örneğin telefon hatları, GSM ağları.
    * 🤗 *Bilgi Notu:* Kendi sahte baz istasyonunuzu (**cellphone tower / IMSI catcher**) kurabilir ve en güçlü sinyali siz yaydığınız için çevredeki cihazların bağlantılarını kendi üzerinize çekebilirsiniz.
  * **İletişim Bilgileri (Contact Information):** Örneğin hedef şirketin yakınındaki bir kafede oturup çalışanların fotoğraflarını çekmek ve isimlerini öğrenmek. Ardından kamuya açık çalışan listelerinden bu kişilerin iletişim bilgilerine ulaşabilirsiniz; böylece bu kişiler sosyal mühendislik saldırılarına açık hale gelirler.
  * **Diğer Kurumlar ve Tedarikçiler Hakkında Bilgiler (Information About Other Organizations):**
    * 🤗 *Gerçek Hayat Senaryosu:* Klima bakım teknisyeni kıyafetiyle binaya gelip *"Merhaba, 14. kattaki klimada bir arıza var"*, *"Rutin bakım için geldik"* veya *"Cihazlarınızdan birinin bakım süresi dolmuş"* diyebilirsiniz. Bir güvenlik görevlisi size eşlik etse bile her hareketinizi dikkatle izlemeyecektir; bu sırada bir **Raspberry Pi** cihazını gizlice yerleştirip elektrik prizine bağlayabilirsiniz. *(Bkz. "Yellow Vest Experiment — Sneaking in EVERYWHERE for FREE" videosu)*.
    * 💡 **Altın Kural (KISS — Keep It Simple, Stupid):** Çok karmaşık senaryoların çalışmama ihtimali yüksektir; plan ne kadar basit ve sade olursa işe yarama olasılığı o kadar artar.

---

## 2. Saldırı Aşaması (Attack Phase)

* Hedef sistemin ele geçirildiği (**compromised**) aşamadır.
* Bir önceki aşamada toplanan bilgiler, aktif bir saldırı gerçekleştirmek için kullanılır.
* **Temel Adımlar:**
  1. Çevre güvenliğini aşmak (**Penetrate the perimeter**)
  2. Hedef edinme / belirleme (**Acquire target**)
  3. Yetki yükseltme (**Escalate privileges**)
  4. Çalıştır, yerleştir ve geri çekil (**Execute, implant, retract**)

### a. Çevre Güvenliğini Aşmak (Penetrating the Perimeter)
* Saldırı Tespit Sistemlerini (**IDS** - Intrusion Detection System) ve güvenlik duvarlarını (**firewall**) atlatmaya (**bypass**) çalışma sürecidir.
* Sınırları test etmenin ve sisteme giriş yolu bulmanın bir yolu da sosyal mühendislik (**social engineering**) kullanmaktır.
* **Güvenlik Duvarı Test Teknikleri (Firewall Testing Techniques):**
  * **ICMP yoklamaları (ICMP probes)**
  * **Erişim kontrolünü denetleme (Checking access control)**
  * **Protokol filtreleme kurallarını değerlendirme (Evaluating protocol filtering rules)**
  * **IDS sistemini değerlendirme (Evaluating IDS)**
* Yoklama (**probing**) işlemleri; çevre savunmasının neleri tespit ettiğini, neleri engellediğini (**drops**) ve neleri tespit edemediğini görmenizi sağlar.
* Kendi özel paketlerinizi oluşturup (**craft own packets** – örneğin kaynak/hedef IP adreslerini değiştirerek) sistemin tepkilerini gözlemleyebilirsiniz *(örneğin belirli bir portun her zaman düşürülüp düşürülmediğini veya portun açık olup yalnızca çalışanların eriştiği VPN üzerinden geçip geçmediğini kontrol etmek)*.
* Hedef olarak seçmek üzere çevre savunmasının arkasında hangi cihazların çalıştığını tespit edin ve aşağıdaki bilgileri toplayarak cihazları numaralandırın (**Enumerate devices**):
  * Cihazın kimliği (**ID of the device**)
  * Açıklaması (**Description**)
  * Ana bilgisayar adı (**Hostname**)
  * Fiziksel konumu (**Physical location**)
  * **IP ve MAC adresi**
    * 🤗 **Bilgi Notu:** MAC adresi cihazın üreticisini (**manufacturer**) öğrenmenizi sağlar. Üretici bilgisi ise cihazda hangi işletim sisteminin çalıştığına dair fikir verir. Kullandıkları cihazları ve bu cihazların nasıl sevk edildiğini öğrenebilirsiniz; hatta dağıtıcıya (**distributor**) gidip büyük bir yönlendirici veya anahtarın (**router/switch**) içine fiziksel tuş kaydediciler (**physical keyloggers**) veya ağ dinleyiciler (**sniffers** – örneğin bir **Raspberry Pi**) yerleştirebilirsiniz.
    * Bu listeyi daha sonra tekrar çapraz kontrol (**cross-check**) ederek ağdaki yetkisiz cihazları tespit etmek de mümkündür.

### b. Hedef Edinme / Belirleme (Target Acquisition)
* Çevre taraması yapılıp sınır aşıldıktan ve hedef bir makine/cihaz seçildikten sonra gerçekleştirilir.
* Daha sonra istismar (**exploit**) edilebilecek zafiyetleri bulmak için zafiyet taramalarını (**vulnerability scans**) içerir.
* **📝 Kapsadığı Faaliyetler:**
  * **Aktif yoklama saldırıları (Active probing assaults):** Ağı taramak ve daha fazla bilgi toplamak.
  * **Zafiyet taramaları çalıştırmak (Running vulnerability scans):** Hedefin hangi güvenlik açıklarına sahip olduğunu görmek için taramaları tamamlamak.
  * **Hizmetlere erişmeye ve veri elde etmeye çalışmak (Attempt to access services and obtain data).**
  * **Güvenilen sistemler ve süreçler değerlendirmesi (Trusted systems and trusted process assessment):** Bilgi toplama sürecinde (örneğin sosyal mühendislik veya şirket araştırması yoluyla) elde edilen kimlik bilgilerini (**credentials**) kullanarak sistemdeki kaynaklara erişmeye çalışmak.
  * Erişebildiğiniz kadar çok veriye ulaşıp dışarı çıkarmaya çalışırsınız.
  * **Maymuncuklama (Pick-locking):** Sisteme sızmak için mümkün olan her yolu kullanarak kilidi açmaya çalışmak.

### c. Yetki Yükseltme (Privilege Escalation)
* 📝 Sisteme ilk erişim sağlandıktan sonra gerçekleştirilir; temel amacı **yüksek yetkili erişim (elevated access)** elde etmektir.
* **Kullanılan Teknikler:**
  * **Parola kırıcılar (Password crackers):** Örneğin kaba kuvvet (**bruteforce**) ve sözlük tabanlı saldırılar (**dictionary-based attack**).
  * **Kod ve yapılandırma zafiyetlerini istismar etme:**
    * Kötü yazılmış güvenlik politikaları (**Poorly written security policies**)
    * Kod veya uygulamalardaki hatalı kodlamalar
    * Web uygulaması sürümünün güncellenmemiş olması ve bu sürümde bilinen bir zafiyet bulunması
    * Sistemdeki kusurları kullanma (örneğin eski sürüm işletim sistemleri)
  * **Truva atları (Trojans)**
  * **Sosyal mühendislik (Social engineering):**
    * *Örnek 1:* E-postalarla ilgili katı bir politika olmadığını fark edersiniz; bir oltalama (**phishing**) e-postası gönderirsiniz ve kişi bağlantıya tıkladığında daha fazla bilgi edinirsiniz (eğer e-posta istemcisi eskiyse rastgele kod bile çalıştırabilirsiniz).
    * *Örnek 2:* Telefonla arayıp ihtiyacınız olan bilgiyi doğrudan sormak (olması gerekenden çok daha fazla işe yarayan bir yöntemdir).
* 🤗 **Gerçek Hayat Gözlemi:** Birçok şirket en son teknolojiye sahip çevre güvenliğine (**state-of-the-art perimeter**) sahiptir; ancak çevre hattının içinde çok eski donanımlar ve işletim sistemleri barındırırlar. Dış güvenliğe verdikleri önemi iç ağ güvenliğine vermezler; bu nedenle çevre hattını bir kez aştığınızda içeride zafiyet bulma ihtimaliniz çok yüksektir.
* **Savunma Önlemleri (Defenses):**
  * Servisleri **en az ayrıcalıklı hesaplarla** (**least privileged accounts**) çalıştırmak.
  * Çok faktörlü kimlik doğrulama ve yetkilendirme (**multi-factor authentication/authorization - MFA**) uygulamak.

### d. Çalıştır, Yerleştir ve Geri Çekil (Execute, Implant, Retract)
* Hedef sistemi zararlı kodlarla ele geçirme sürecini kapsar.
* **Kullanılan Teknikler:**
  * **DoS ve DDoS saldırıları**
  * Rastgele kod çalıştırmak (**execute arbitrary code**) için arabellek taşmaları (**buffer overflows**)
  * Virüsler (**viruses**), Truva atları (**trojans**) ve kök kullanıcı takımları (**rootkits**) kullanmak
  * Arka kapılar (**backdoors**) kurmak
* **Geri Çekilme (Retract):** Arkada hiçbir iz bırakmadan sistemden çıkış yapabilmektir.
  * Geride bırakılan izler şüphe uyandırabilir ve bunun sonucunda zafiyetler yamalanarak aynı yöntemle hedef makineye tekrar erişim sağlamanız imkansız hale gelir.
  * Kalıcı uzaktan erişim (**persistent remote access**) sağlamak için sistemde bulunduğunuzu gösteren tüm günlük kayıtlarını (**logs**) silin.
  * 💡 **Önemli İpucu:** Rastgele bir taramada yakalanmamak için hedefin kullandığı antivirüs yazılımlarını tespit edin ve çalıştıracağınız kodları aynı antivirüs ve güvenlik önlemlerine sahip bir sanal makinede (**VM**) önceden test edin.
  * Eğer bir alarm tetiklenirse tespit edilmiş olabilirsiniz; bunu mutlaka rapora ekleyin ve bu uyarının savunma ekibi tarafından incelenip incelenmediğini sonucuna yazın.

---

## 3. Saldırı Sonrası Aşama (Post-Attack Phase)

* Sızma testi uzmanı sistemi **test öncesi durumuna (pretest state)** geri döndürür.
* ❗ **Yasal Uyarı:** Kazara ya da kasıtlı olarak sistemde hiçbir aracınızı veya izini bırakmayın; her iki durum da yasaları ihlal eder.
* **Yapılması Gereken İşlemler (Examples):**
  * Yüklenen tüm zararlı yazılımları ve rootkitleri silmek (**Delete any malware/rootkit installed**)
  * Silinen tüm dosyaları kurtarmak (**Recover all files that were deleted**)
  * Yükseltilmiş tüm yetkileri eski haline döndürmek (**Reverse any elevated privileges**)
  * Ağ ayarlarını orijinal durumuna getirmek (**Restore network settings to its original state**)
  * Oluşturulan zafiyetleri ve istismar kodlarını kaldırmak (**Remove created vulnerabilities and exploits**)
  * Tüm faaliyetlerin, sonuçların ve güvenlik açıklarının temiz ve eksiksiz bir kaydını / dokümantasyonunu (**Documentation / clear log**) oluşturmak.
