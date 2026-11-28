# Sızma Testi (Penetration Testing)

* Aşağıdaki amaçlarla gerçekleştirilen kontrollü bir güvenlik saldırısı simülasyonudur:
  * Zafiyetleri keşfetmek ve belgelemek (**discover vulnerabilities and document**)
  * Sistemin güvenlik seviyesini değerlendirmek (**evaluate the security**)
* Bir kurumun bilgi güvenliğindeki tasarım zayıflıklarının, teknik kusurların ve zafiyetlerin ayrıntılı analizidir.
* **Örnekler:** Oltalama (**phishing**) testleri • Sözlük saldırıları (**dictionaries**) kullanarak kimlik doğrulamayı test etme • Bir yönlendiricinin (**router**) güncelliğini yitirmiş (**obsolete**) bir işletim sistemi kullanıp kullanmadığını kontrol etme.

---

## Sızma Testinin Amaçları (Purpose)

* **Tehditleri tanımlamak (Identify threats)**
* **Güvenlik harcamalarını azaltmak (Reduce security expenses):**
  * *Örnek:* Şirketin mevcut kapasitesi için yeterli olacak ve aynı zamanda güvenli kalacak daha uygun maliyetli router ve switch modelleri önerebilirsiniz.
  * **ROSI (Return on Security Investment — Güvenlik Yatırımının Geri Dönüşü):** Örneğin, istenmeyen e-postaların (**junk e-mails**) şirkete maliyeti çok yüksekse ve anti-spam sistemi kurulduğunda şirket bu maliyeti tamamen geri kazanıyorsa **%100 geri ödeme (payback)** sağlanmış olur.
* **Kapsamlı bir güvenlik değerlendirmesi sunmak (Provide complete security assessment)**
* **Endüstri standartlarını ve düzenlemelerini korumak (Maintain industry standards and regulations)**
* **En iyi uygulamaları takip etmek (Follow best practices)**
* **Güvenlik kontrollerini test etmek (Test security controls)**
* **Mevcut güvenlik altyapısını iyileştirmek (Improve current security infrastructure)**
* **Kritik / ciddi zafiyetlere özel önem vermek (Pay particular attention to severe vulnerabilities):**
  * *Örnek:* Tek bir zafiyetin kuruma ne tür ve ne büyüklükte bir zarar verebileceğini somut şekilde açıklamak.
* **İstismarları önlemeye yönelik adımlar hazırlamak (Prepare steps for preventing exploitations)**
* **Ağ güvenlik cihazlarını test etmek (Test network security devices)**

---

## İyi Bir Sızma Testi İçin Temel Faaliyetler (Activities for a Good Penetration Test)

1. **Sızma Testi Parametrelerini Tanımlamak (Defining the Penetration Test Parameters):**
   * Sızma testi uzmanının (**pen-tester**) neleri yapabileceğini ve neleri yapamayacağını net olarak belirtir; her iki tarafça da imzalanmalıdır.
2. **Yetkin Sızma Testi Uzmanlarıyla Çalışmak (Engaging Skilled Penetration Testers):**
   * Uzmanlık ve güvenilirlik kritik öneme sahiptir.
3. **Gizlilik Sözleşmesine Uymak (Following Non-Disclosure Agreement - NDA):**
   * Şirketler kötü şöhrete sahip (örneğin daha önce gizlilik sözleşmesini ihlal etmiş) kişilerle çalışmak istemezler.
4. **Uygun Testleri Seçmek (Selecting Appropriate Tests):**
   * Şirket ve sızma testi uzmanı tarafından birlikte belirlenir; testlerin **maliyet/fayda oranı (cost/benefit ratio)** hesaplanır.
5. **Bir Metodoloji Kullanmak ve Takip Etmek (Using and Following a Methodology):**
   * 💡 **Önemli İpucu:** Zaman kazanmak ve dokümantasyonu kolaylaştırmak için bilinen tüm zafiyetlere karşı sistemli test yapmak en iyi yaklaşımdır.
6. **Test Sonuçlarını Belgelemek (Documenting the Results of the Test):**
   * Bulguların eksiksiz kayıt altına alınması ve nihai bir rapor (**final report**) oluşturulmasıdır.

---

## Güvenlik Denetimi, Zafiyet Değerlendirmesi ve Sızma Testi Karşılaştırması

| Kriter / Kapsam | Güvenlik Denetimi (Security Audit) | Zafiyet Değerlendirmesi (Vulnerability Assessment) | Sızma Testi (Penetration Test) |
| :--- | :--- | :--- | :--- |
| **Temel Odak** | **Uyumluluk (Compliance):** Kurumun güvenlik standartlarına ve politikalarına uyup uymadığını denetler. | Ağdaki ve sistemdeki zafiyetleri bulur ve listeler. | Hem **güvenlik denetimi** hem de **zafiyet değerlendirmesini** kapsar; sistemdeki zafiyetleri bulur ve güvenliği değerlendirir. |
| **İstismar (Exploitation)** | Yapılmaz; personel görüşmeleri, taramalar, erişim kontrolleri ve fiziksel erişim analizi yapılır. | Zafiyetlerin istismar edilebilir olup olmadığını veya potansiyel zararını **belirtmez**. | Saldırganların tespit edilen zafiyetleri **nasıl istismar edebileceğini** uygulamalı olarak gösterir. |
| **Çıktı / Çözüm** | Standartlara uyum raporu sunar. | Bulunan açıkların listesini sunar. | Zafiyetleri önlemek için hangi somut tedbirlerin alınması gerektiğini söyler. |

---

## Mavi, Kırmızı ve Mor Takım Kavramları (Blue, Red and Purple Teaming)

* Şirket içinde veya bazen şirket dışından iki ekibin birbirine karşı mücadele ettiği savunma/saldırı simülasyonudur.
* Bayrak yakalama (**Capture the Flag - CTF**) yarışmasına benzer; kırmızı takım saldırgan (**aggressor**), mavi takım ise savunmacıdır (**protects**).
* Tam kapsamlı bir sızma testi için dışarıdan bir şirket tutmaya kıyasla genellikle **daha uygun maliyetlidir (cost-efficient)**.

### 1. Mavi Takım (Blue Team)
* **Savunmacı (Defender):** Saldırganları (**Red Team**) tespit eder ve olası saldırıları önceden tahmin eder.
* Güvenliği analiz etmek için sisteme **tam erişime (full access)** sahiptir.

### 2. Kırmızı Takım (Red Team)
* **Saldırgan (Attacker):** Sistemdeki zafiyetleri bulur ve gerçek saldırganların neler yapabileceğini incelemek için sisteme sızar.
* Başlangıçta sisteme **hiçbir erişimi yoktur (no access)**.

### 3. Mor Takım (Purple Team)
* **Her İki Dünyanın Birleşimi (Both Worlds):** Hem saldırı senaryolarını uygular hem de sistemdeki açıkları onarır ve iyileştirme önerileri sunar.

---

## Sızma Testi Türleri (Types of Penetration Testing)

* Temel olarak **Beyaz Kutu (White Box)**, **Siyah Kutu (Black Box)** ve **Gri Kutu (Grey Box)** testlerinden oluşur.
* 💡 **Önemli İpucu:** Kutu ne kadar karanlıksa (bilgi ne kadar azsa), test sonuçları o kadar güvenilir/gerçekçi olur ve maliyetler o kadar artar. Çünkü "hiçbir şey bilmemekten bir şeyler elde etmeye" gitmek (bir şeyler bilerek başlamak yerine), gerçek dünyadaki siber saldırıları birebir simüle eder ancak çok daha fazla zaman alır.

### 📝 Her Bir Test Türünün Uygulanma Biçimleri

#### 1. Duyurulmuş ve Duyurulmamış Testler (Announced vs. Unannounced)
* **Duyurulmuş Test (Announced Testing):**
  * IT ekibi güvenliğin test edildiğinin farkındadır.
  * Genellikle IT yöneticilerinin farklı bileşenleri test etmeniz için size erişim izni verdiği belirli bir ağ segmenti test edilirken gerçekleşir.
* **Duyurulmamış Test (Unannounced Testing):**
  * IT ekibi güvenliğin test edildiğinden habersizdir (savunma ekibinin gerçek tepki süresini ölçer).

#### 2. İç ve Dış Testler (Internal vs. External)
* **İç Test (Internal):** Kurumsal ağın (**corporate network**) içerisindeki varlıkları hedef alır.
* **Dış Test (External):** Web, e-posta (**mail**) ve **FTP** sunucuları gibi doğrudan internete açık (**internet-facing**) varlıkları hedef alır.

---

### Siyah Kutu Testi (Black Box Testing)
* Diğer adlarıyla **Sıfır Bilgi Testi (Zero-Knowledge Testing)**, *blackbox testing* veya *black-box testing* olarak bilinir.
* 📝 Test uzmanlarının (**testers**) müşterinin altyapısı hakkında çok az bilgisi vardır.
* **Temel Hedef:** Dışarıdan gelen bir hack saldırısını veya siber savaş saldırısını simüle etmektir.
* Savunma mekanizmalarının test edilmesi için son derece gerçekçi bir senaryo sunar; ancak yürütülmesi çok daha fazla zaman aldığı için **daha maliyetli** olabilir.

#### Siyah Kutu Alt Türleri: Kör ve Çift Kör Testler
* **Kör Test (Blind Testing):**
  * Test uzmanının hedef hakkında çok az bilgisi vardır veya hiç bilgisi yoktur.
  * Hedefin kendisi (örneğin sistem yöneticisi) testten ve kapsamından haberdardır.
  * Gerçek bir saldırganın neler yapacağını uygulamalı olarak gösterir.
* **Çift Kör Test (Double-Blind Testing):**
  * Diğer adıyla **zero-knowledge approach** olarak bilinir.
  * Ne sızma testi uzmanı ne de hedef kurum/ekip birbirinden haberdardır.
  * En iyi ve en güvenilir sonuçları verir; ancak gerçekleştirilmesi **en zor, en zaman alıcı ve en pahalı** yöntemdir.

### Gri Kutu Testi (Grey Box Testing)
* Diğer yazımları: *greybox testing*, *grey-box testing*, *gray box testing*, *graybox testing*, *gray-box testing*.
* 📝 Test uzmanı **kısmi bilgiye (partial knowledge)** sahiptir; yani iç işleyiş hakkındaki bilgisi sınırlıdır.
* Siyah kutu ve beyaz kutu testlerinin birleşimidir (**hybrid**).
* Aksi takdirde elde edilmesi çok zor ve zaman alıcı olacak temel bilgilerin baştan verilmesi sayesinde test maliyetini düşürmeye yardımcı olur.

### Beyaz Kutu Testi (White Box Testing)
* Diğer adlarıyla **Tam Bilgi Testi (Complete-Knowledge Testing)**, *whitebox testing* veya *white-box testing* olarak bilinir.
* 📝 Test uzmanı şirketi en ince ayrıntısına kadar (**inside out**) bilir; ağ yapısının, altyapının ve politikaların tamamen farkındadır (örneğin alt ağların/**subnets** haritası, güvenlik duvarlarının/**firewalls** kural listesi, saldırı tespit sistemi/**IDS** ayrıntıları).
* Maliyet etkindir (**cost-effective**) ve özellikle tek bir bileşen test edilirken çok verimlidir.

---

## Güvenlik Testi Metodolojisi (Security Testing Methodology)

* Sistemin güvenlik mekanizmalarındaki zafiyetleri bulmaya yönelik sistematik yaklaşımdır.
* Güvenlik denetimi (**security audit**), zafiyet değerlendirmesi (**vulnerability assessment**) ve sızma testi (**penetration test**) sırasında kullanılır.
* 💡 **Önemli İpucu:** İyi bir güvenlik testi metodolojisi kullanmak, tekrarlanabilir ve tutarlı bir çerçeve (**repeatable framework**) sağlar.

### Özel / Ticari Metodolojiler (Proprietary Methodologies)
* Genellikle sızma testi hizmeti sunan güvenlik şirketleri tarafından geliştirilir ve bu nedenle gizli tutulur.
* **IBM:** Orta ölçekli şirketler için iyidir; fazla efor gerektirmeden hızlı sonuç verir.
* **McAfee Foundstone:** Ağırlıklı olarak büyük kurumsal şirketlerde (**enterprises**) kullanılır. Genel değil de özel (**custom**) olarak geliştirilmiş bileşenlerin gözden kaçma ihtimali yüksektir.
* **EC-Council LPT (Licensed Penetration Tester):** Kapsamlı denetim ve sızma testi çerçevesi (**Auditing framework**).

### Açık Kaynaklı Metodolojiler (Open-Source Methodologies)
* Kamuya açıktır ve herkes tarafından ücretsiz olarak kullanılabilir.

#### 1. OWASP (Open Web Application Security Project)
* Web uygulaması güvenliği alanında ücretsiz makaleler, metodolojiler, dokümantasyonlar, araçlar ve teknolojiler üreten çevrimiçi topluluktur.
* En yaygın zafiyetleri ve bunların nasıl düzeltileceğini anlatan **Top 10** listeleri yayınlar:
  * *Web Application Top 10 Threats*
  * *Docker Top 10*
  * *Top 10 Mobile Threats*
* Geliştiriciler ve sistem mimarları (kodlama ve uygulamalarla çalışan herkes) için son derece faydalıdır.

#### 2. OSSTMM (Open Source Security Testing Methodology Manual)
* Açık kaynaklı güvenlik testi metodolojisi kılavuzudur.
* Sızma testlerini standartlaştırmayı ve tutarlı hale getirmeyi amaçlayan standart test setleri sunar.
* **Üç Tür Uyumluluk (Compliance) Tanımlar:**
  * **Sözleşmeye Dayalı (Contractual):** Bir endüstri veya hükümet dışı grup tarafından zorunlu kılınan gereksinimler.
  * **Yasal (Legislative):** Hükümet / devlet tarafından zorunlu kılınan düzenlemeler.
  * **Standartlara Dayalı (Standards-Based):** Bir grup veya kuruluş tarafından sertifikalandırılmak için önerilen ve uyulması gereken eylemler.

#### 3. ISSAF (Information Systems Security Assessment Framework)
* *"Bir sızma testi nasıl yürütülür?"* sorusuna adım adım yanıt veren bir kullanım kılavuzu niteliğindedir.

#### 4. NIST (National Institute of Standards and Technology)
* ABD federal teknoloji kurumudur.
* Uyum sağlanması gereken birçok güvenlik standardı yayınlar, kapsamlı araştırmalar yapar ve sonuçlarını kamuya açıklar.
* **Örnekler:** *NIST SP 800-53*, *NIST Bulut Bilişim Tanımı (NIST definition of cloud computing)*.
