# Yasalar, Standartlar ve Düzenlemeler (Laws, Standards, and Regulations)

## Hukuk Sistemleri (Legal Systems)

* Dünyada iki ana hukuk sistemi kategorisi vardır; birçok ülkenin hukuk sistemi bu ikisinin bir karışımını kullanır:

### 1. Ortak Hukuk / İçtihat Hukuku (Common Law)
* Mahkemeler tarafından oluşturulan yasal emsallere (**legal precedents**) dayanan yazılı olmayan yasalardır.
* **Örnek Ülkeler:** ABD, Birleşik Krallık (UK), Hindistan ve Kanada.
* **İki Ana Dalı Vardır:**
  * **Medeni Hukuk (Civil Law — Common Law içinde):** Bireyler, kurumlar veya her ikisi arasındaki anlaşmazlıkları ele alır; uyuşmazlık çözümüne ve mağdurun tazmin edilmesine (**victim compensation**) odaklanır.
  * **Ceza Hukuku (Criminal Law):** Cezalandırma (**punishment**) ve rehabilitasyon süreçlerini içerir; kişinin kendisi dahil olmak üzere insanların mülkiyetini, sağlığını, güvenliğini ve ahlaki refahını tehdit eden veya tehlikeye atan davranışları yasaklar.

### 2. Kıta Avrupası / Medeni Hukuk (Civil Law)
* Yazılı kanunların ve yasal kodların (**codified statutes and legal codes**) hakim olduğu hukuk sistemidir.
* **Örnek Ülkeler:** Almanya, Fransa, İspanya, İsveç ve **Türkiye** dahil olmak üzere ülkelerin çoğunluğu.

---

## PCI DSS (Payment Card Industry Data Security Standard)

* **Ödeme Kartı Endüstrisi Veri Güvenliği Standardı** anlamına gelir.
* Kartlı ödemeleri kabul eden kurumlar ve kartlı ödeme sürecine dahil olan tüm kuruluşlar için geçerlidir.
* Küresel bir veri güvenliği standardıdır ve en iyi güvenlik uygulamalarını (**best security practices**) sunan sağduyulu adımlardan oluşur.
* 📝 **Sızma Testi (Penetration Test) Kuralı:** Bir sızma testi sırasında kart sahibi verilerine (**cardholder data**) erişilirse, test uzmanının kurumu derhal bilgilendirmesini zorunlu kılar:
  > *"Sızma testi sırasında kart sahibi verilerine erişilirse, test uzmanının kurumu derhal bilgilendirmesi önemlidir."* (PCI DSS Rehberi tavsiyesi)
* 🔗 **Ekstra Kaynak:** [PCI Security Standards Council Resmi Rehberi](https://pcisecuritystandards.org)

### PCI DSS Gereksinimleri (12 Temel Madde)

#### Güvenli Bir Ağ Kurmak ve Sürdürmek (Build and Maintain a Secure Network)
* **(1)** Bir güvenlik duvarı (**firewall**) kurmak ve bakımını sürdürmek.
* **(2)** Herhangi bir güvenlik parametresi (örneğin parolalar) için üretici tarafından sağlanan varsayılan ayarları (**vendor-supplied defaults**) kullanmamak.

#### 📝 Kart Sahibi Verilerini Korumak (Protect Cardholder Data)
* **(3)** Depolanan kart sahibi verilerini korumak (**Protect stored data**):
  * Kart sahibi verilerinin depolanması önerilmez; ancak depolanması gerekiyorsa mutlaka şifrelenmeli (**encrypted**) veya özetlenmelidir (**hashed**).
  * PIN ve **CAV2 / CVC2 / CVV2 / CID** güvenlik kodları dahil olmak üzere manyetik şerit veya çip üzerindeki hassas verileri **asla depolamayın**.
* **(4)** Kart sahibi verilerinin halka açık ağlar (**public networks**) üzerinden iletimini şifrelemek (**Encrypt transmission**).

#### Bir Zafiyet Yönetim Programı Sürdürmek (Maintain a Vulnerability Management Program)
* **(5)** Antivirüs yazılımı kullanmak ve düzenli olarak güncellemek.
* **(6)** Güvenli sistemler ve uygulamalar geliştirmek ve sürdürmek.

#### 📝 Güçlü Erişim Kontrolü Önlemleri Uygulamak (Implement Strong Access Control Measures)
* **(7)** Kart sahibi verilerine erişimi, iş gereksinimi (**business need-to-know** – bilmesi gereken ilkesi) ile sınırlandırmak.
* **(8)** Bilgisayar erişimi olan her kişiye benzersiz bir kimlik (**unique ID**) atamak.
* **(9)** Kart sahibi verilerine fiziksel erişimi kısıtlamak:
  * Yedekleme medyalarını güvenli bir konumda, tercihen tesis dışında (**off-site**) saklamak.
  * Yedekleme medyalarının güvenli olduğunu **en az yılda bir kez** gözden geçirmek ve onaylamak.

#### 📝 Ağları Düzenli Olarak İzlemek ve Test Etmek (Regularly Monitor and Test Networks)
* **(10)** Ağ kaynaklarına ve kart sahibi verilerine yapılan tüm erişimleri takip etmek ve izlemek (**Track and monitor**).
* **(11)** Güvenlik sistemlerini ve süreçlerini düzenli olarak test etmek:
  * **(11.1)** Kablosuz erişim noktalarının (**wireless access points**) varlığını **üç ayda bir (quarterly)** test etmek.
  * **(11.2)** Ağ zafiyet taramalarını (**network vulnerability scans**) **en az üç ayda bir** ve önemli herhangi bir değişiklikten sonra gerçekleştirmek.
  * **(11.3)** Sızma testlerini (**penetration testing**) **en az yılda bir kez** ve önemli herhangi bir değişiklikten sonra gerçekleştirmek.

#### Bir Bilgi Güvenliği Politikası Sürdürmek (Maintain an Information Security Policy)
* **(12)** Tüm personel ve yükleniciler için bilgi güvenliğini ele alan bir politikayı yürürlükte tutmak ve sürdürmek.

---

## ISO/IEC 27000 Serisi (ISO/IEC 27000-Series)

* Dünya çapında kabul gören bilgi güvenliği standartları bütünüdür; **BGYS Standartlar Ailesi (ISMS Family of Standards)** veya **ISO27K** olarak da bilinir.
* **ISO/IEC Açılımı:** *Uluslararası Standardizasyon Örgütü (ISO)* ve *Uluslararası Elektroteknik Komisyonu (IEC)*.

### ISO/IEC 27001:2013
* **Resmi Başlığı:** *"Bilgi teknolojisi – Güvenlik teknikleri – Bilgi güvenliği yönetim sistemleri – Gereksinimler"* (*Information technology - Security Techniques - Information security management systems — Requirements*).
* Kurumun Bilgi Güvenliği Yönetim Sistemi (**BGYS / ISMS**) için gereksinimleri tanımlar ve bir risk yönetimi süreci uygular.
* **Kullanım Amaçları:**
  * Güvenlik gereksinimleri ve hedefleri oluşturmak.
  * Güvenlik risklerini yönetmenin maliyet etkinliğini (**cost efficiency**) sağlamak.
  * Yasalara ve düzenlemelere uyulduğundan emin olmak.
  * Yeni bilgi güvenliği süreçleri tanımlamak.
  * Mevcut bilgi güvenliği süreçlerini belirlemek ve netleştirmek.
  * Bir kurumdaki bilgi güvenliği yönetimi faaliyetlerinin mevcut durumunu saptamak.
  * Kurumsal bilgi güvenliğini hayata geçirmek.
  * Müşterilere ve paydaşlara ilgili güvenlik bilgilerini (güvencesini) sunmak.

### ISO/IEC 27002
* **Resmi Başlığı:** *"Bilgi teknolojisi – Güvenlik teknikleri – Bilgi güvenliği kontrolleri için uygulama kuralları"* (*Information technology – Security techniques – Code of practice for information security controls*).
* En iyi uygulamaları (**best-practices**) hayata geçirmek için bilgi güvenliği kontrolleri sunar.
* **Kapsadığı Kontroller:** Erişim kontrolü (**Access Control**), Kriptografi (**Cryptography**), Fiziksel ve çevresel güvenlik (**Physical and environmental security**) vb.

---

## HIPAA (Health Insurance Portability and Accountability Act)

* **Sağlık Sigortası Taşınabilirlik ve Sorumluluk Yasası** anlamına gelir.
* 📝 Tıbbi bilgilerin veri gizliliğini ve korunmasını sağlar.
* Sürece dahil olan tüm kuruluşlar için idari (**administrative**), fiziksel (**physical**) ve teknik (**technical**) koruma önlemlerini belirler.
* 🤗 **Tarihçesi:** Başlangıçta insanların örneğin iş değiştirirken sağlık sigortalarını kaybetmelerini önlemek amacıyla oluşturulmuş; daha sonra sağlık işlemlerinin maliyetlerini ve idari yüklerini azaltmak için genişletilmiştir.

### HIPAA İşlemleri (HIPAA Transactions)
* **Sağlık İşlemi (Healthcare Transaction):** Sağlık hizmetleriyle ilgili finansal veya idari faaliyetleri yürütmek amacıyla iki taraf arasında gerçekleştirilen elektronik bilgi alışverişidir. Genellikle talep/fatura (**claims**) ve kayıt (**enrollment**) verileriyle temsil edilir *(örneğin bir sağlık hizmeti sağlayıcısının, tıbbi hizmetlerin ödemesini talep etmek için bir sağlık planına talep göndermesi)*.
* **📝 Standart İşlemler (Standard Transactions):** HIPAA kapsamında ABD Sağlık ve İnsani Hizmetler Bakanlığı (**HHS / HSA**) tarafından kabul edilen standartlardır:
  * Ödeme ve havale bildirimi (**Payment and remittance advice**)
  * Talep durumu (**Claims status**)
  * Uygunluk sorgulama (**Eligibility**)
  * Prim ödemesi (**Premium payment**)
  * Kayıt ve kayıt silme (**Enrollment and disenrollment**)
  * Sevkler ve yetkilendirmeler (**Referrals and authorizations**)

### HIPAA Kuralları (HIPAA Rules)
1. **Elektronik İşlem ve Kod Setleri Standartları (Electronic Transaction and Code Sets Standards):** Elektronik işlem gerçekleştiren her sağlık hizmeti sağlayıcısının aynı sağlık işlemlerini, kodlarını ve tanımlayıcılarını kullanması gerekir.
2. **Güvenlik Kuralı (Security Rule):** Elektronik sağlık bilgilerinin gizliliğini (**confidentiality**), bütünlüğünü (**integrity**) ve güvenliğini sağlar.
3. **Yaptırım / Uygulama Kuralı (Enforcement Rule):** Uyumluluk, soruşturmalar, ihlaller ve duruşma prosedürlerine ilişkin hükümleri ayrıntılandırır.
4. **Gizlilik Kuralı (Privacy Rule):** Bir kişinin sağlık bilgilerini korur ve bu bilgilere kimin erişebileceğini tanımlar.
   * **İdari Önlemler (Administrative Safeguards):** Risk analizi yapma, çalışan eğitimi, güvenlik politikaları ve prosedürleri, iş ortağı sözleşmeleri (**business associate agreements**).
   * **Fiziksel Önlemler (Physical Safeguards):** Erişim kontrolleri, iş istasyonları (örneğin dizüstü bilgisayarlar) için politikalar, iş istasyonu güvenliği.
   * **Teknik Önlemler (Technical Safeguards):** Erişim kontrolü (**access control**), denetim kontrolü (**audit control**), bütünlük kontrolü (**integrity control**), iletim güvenliği (**transmission security**).

### 📝 Ulusal Tanımlayıcı Gereksinimleri (National Identifier Requirements)
* **Ulusal Sağlayıcı Tanımlayıcısı (National Provider Identifier - NPI):** Kapsam dahilindeki sağlık hizmeti sağlayıcıları için kullanılan **10 haneli** numaradır.
* **Ulusal Sağlık Planı Tanımlayıcısı (National Health Plan Identifier - NHI):** Sağlık planlarını tanımlamak için kullanılan tanımlayıcıdır.
* **İşveren Tanımlayıcı Standardı (Employer Identifier Standard):** Standart işlemlerde işverenleri tanımlayan numaradır.

---

## FISMA (Federal Information Security Management Act)

* **Federal Bilgi Güvenliği Yönetim Yasası** anlamına gelir.
* 📝 Federal veri güvenliği standartlarını ve kılavuzlarını düzenleyen ABD mevzuatıdır.
* Devlet bilgilerini, operasyonlarını ve varlıklarını çeşitli tehditlere karşı korur.
* **Sağladığı Standartlar ve Rehberlik:**
  * **Standartlar:** Bilgiyi ve bilgi sistemlerini misyon etkisine (**mission impact**) göre kategorize etme; bilgi ve bilgi sistemleri için minimum güvenlik gereksinimlerini belirleme.
  * **Rehberlik (Guidance):** Bilgi sistemleri için uygun güvenlik kontrollerini seçme, bu kontrolleri değerlendirme ve bilgi sistemlerinin güvenlik yetkilendirmesini (**security authorization**) gerçekleştirme.

### NIST SP 800-53
* *National Institute of Standards and Technology Special Publication 800-53* ifadesinin kısaltmasıdır.
* 📝 Federal bilgi sistemleri ve kurumlar için güvenlik ve gizlilik kontrollerini tanımlar; **FISMA uyumluluğuna** yardımcı olan temel kılavuzdur.

---

## Sarbanes-Oxley Yasası (Sarbanes-Oxley Act - SOX)

* **SOX** veya **Sarbanes-Oxley Yasası** olarak da bilinir; bir ABD federal yasasıdır.
* Kurumsal açıklamaları daha güvenilir ve doğru hale getirerek **yatırımcıları korumayı** amaçlar.
* Kurumların hangi kayıtları ve ne kadar süreyle saklaması gerektiğini düzenler *(örneğin bankaların finansal raporları çok uzun süre saklaması gerekir)*.

### Yasanın İçerdiği 11 Başlık (11 Titles)
1. Halka Açık Şirketler Muhasebe Gözetim Kurulu (**Public Company Accounting Oversight Board**)
2. Denetçi Bağımsızlığı (**Auditor Independence**)
3. Kurumsal Sorumluluk (**Corporate Responsibility**)
4. Geliştirilmiş Finansal Açıklamalar (**Enhanced Financial Disclosures**)
5. Analist Çıkar Çatışmaları (**Analyst Conflicts of Interest**)
6. Komisyon Kaynakları ve Yetkisi (**Commission Resources and Authority**)
7. Çalışmalar ve Raporlar (**Studies and Reports**)
8. Kurumsal ve Cezai Dolandırıcılık Sorumluluğu (**Corporate and Criminal Fraud Accountability**)
9. Beyaz Yakalı Suç Cezalarının Artırılması (**White-Collar-Crime Penalty Enhancement**)
10. Kurumsal Vergi Beyannameleri (**Corporate Tax Returns**)
11. Kurumsal Dolandırıcılık Sorumluluğu (**Corporate Fraud Accountability**)

---

## DMCA (Digital Millennium Copyright Act)

* **Dijital Binyıl Telif Hakkı Yasası** anlamına gelir; ABD'deki telif hakkı yasalarıdır.
* **Uyguladığı Uluslararası Anlaşmalar:**
  * **WIPO** (*World Intellectual Property Organization* – Dünya Fikri Mülkiyet Örgütü) Telif Hakkı Anlaşması
  * **WIPO** İcralar ve Fonogramlar Anlaşması (*Performances and Phonograms Treaty*)
* Fikri mülkiyet hırsızlığına karşı koruma sağlar *(örneğin dijital platformlar size ait içeriklerden izinsiz kazanç elde edemez ve çoğu platformda hak ihlali bildirimi yapabileceğiniz telif hakkı bildirim mekanizmaları bulunur)*.

### Yasanın İçerdiği Beş Başlık (Five Titles)
1. WIPO Anlaşmasının Uygulanması (**WIPO Treaty Implementation**)
2. Çevrimiçi Telif Hakkı İhlali Sorumluluk Sınırlaması (**Online Copyright Infringement Liability Limitation**)
3. Bilgisayar Bakımı veya Onarımı (**Computer maintenance or repair**)
4. Çeşitli Hükümler (**Miscellaneous provisions**)
5. Belirli Özgün Tasarımların Korunması (**Protection of certain original designs**)

---

## COBIT (Control Objectives for Information and Related Technologies)

* **ISACA** tarafından bilgi teknolojileri (**IT**) yönetimi ve IT yönetişimi (**IT governance**) için oluşturulmuş çerçevedir.
* Şirketlerin yasalara uymasına, daha çevik (**agile**) olmasına ve daha fazla kazanç elde etmesine yardımcı olur; iş birimleri ile IT arasında köprü kurar.
* **COSO, ITIL, BiSL, ISO 27000, CMMI, TOGAF ve PMBOK** çerçeveleriyle uyumlu çalışır.

### IT Yönetimi Süreçleri (5 Temel Alan)
1. **Değerlendir, Yönlendir ve İzle (Evaluate, Direct and Monitor - EDM)**
2. **Hizala, Planla ve Organize Et (Align, Plan and Organize - APO)**
3. **İnşa Et, Edin ve Uygula (Build, Acquire and Implement - BAI)**
4. **Teslim Et, Hizmet Ver ve Destekle (Deliver, Service and Support - DSS)**
5. **İzle, Değerlendir ve Ölç (Monitor, Evaluate and Assess - MEA)**

### COBIT Bileşenleri (Components)
* **Çerçeve (Framework):** IT hedeflerini ve en iyi uygulamaları iş gereksinimleriyle ilişkilendirir.
* **Süreç Tanımları (Process Descriptions):** Planlama, inşa etme, çalıştırma ve izleme için ortak bir dil oluşturan süreç modelidir.
* **Kontrol Hedefleri (Control Objectives):** Yönetim tarafından dikkate alınması gereken üst düzey gereksinimlerdir.
* **Yönetim Kılavuzları (Management Guidelines):** Sorumluluk atamaya, hedefler üzerinde anlaşmaya, performansı ölçmeye ve diğer süreçlerle olan ilişkileri göstermeye yardımcı olur.
* **Olgunluk Modelleri (Maturity Models):** Her bir süreç için olgunluk ve yetkinlik seviyesini değerlendirir ve eksikliklerin giderilmesine yardımcı olur.

---

## Avrupa Birliği Yasaları (EU Laws)

### Standart Sözleşme Maddeleri (Standard Contractual Clauses - SCCs)
* AB merkezli veri ihracatçıları (**data exporters**) ile AB dışındaki veri ithalatçıları (**data importers**) arasında yapılan hukuki sözleşmedir.
* Avrupa Birliği'nden (AB), veri koruma haklarının daha düşük seviyede olduğu ülkelere gönderilen kişisel verileri korur.
* Veri sahiplerinin hak ve özgürlükleri için yeterli koruma sunduğu kabul edilmeyen bölgelerde **GDPR** gereksinimlerinin karşılanmasını garanti eder.

### AB–ABD Gizlilik Kalkanı (EU–US Privacy Shield)
* **PrivacyShield** olarak da bilinir; AB ile ABD arasındaki ticari amaçlı kişisel veri alışverişlerini düzenleyen çerçevedir.
* ABD şirketlerinin AB kuruluşlarından daha kolay kişisel veri almasını sağlamak amacıyla oluşturulmuştur.
* AB vatandaşlarını devlet gözetimine (**government snooping**) karşı yeterince korumadığı gerekçesiyle **16 Temmuz 2020** tarihinde geçersiz kılınmıştır.

### Güvenli Liman (Safe Harbor)
* *International Safe Harbor Privacy Principles* olarak da bilinir; özel kuruluşlardan müşteri verisi sızıntısını önlemek amacıyla ABD ve AB arasında imzalanmıştır.
* **7 Temel İlkesi:**
  1. Bildirim (**Notice**)
  2. Seçim / Vazgeçme hakkı (**Choice** – *opt out*)
  3. İleriye dönük aktarım (**Onward transfer** – yalnızca uyumlu şirketlerle paylaşım)
  4. Güvenlik (**Security**)
  5. Veri bütünlüğü (**Data integrity**)
  6. Erişim (**Access** – bireyler tarafından verilere erişilebilmesi ve silinebilmesi)
  7. Yaptırım / Uygulama (**Enforcement**)
* **Ekim 2015** tarihinde yürürlükten kaldırılmış ve yerini **EU–US Privacy Shield** almıştır.

### GDPR (General Data Protection Regulation — Genel Veri Koruma Tüzüğü)
* AB vatandaşlarının kişisel verilerinin işlenmesini düzenler.
* Kişisel veriler AB'den toplandığı sürece hem **AB içinde** hem de **AB dışında** geçerlidir.
* Veri toplamak için açık rıza (**consent**) gerektirir.
* **Tasarımda Gizlilik (Privacy by Design):** Sistemlerin en başından itibaren gizlilik ve güvenlik önlemleriyle tasarlanmasını zorunlu kılar.
* **Bireylere Tanıdığı Temel Haklar:**
  * Bilgilendirilme hakkı (**Right to be informed**)
  * Erişim hakkı (**Right of access**)
  * Düzeltme hakkı (**Right to rectification**)
  * Silme hakkı / Unutulma hakkı (**Right to erasure / right to be forgotten**)
  * İşlemeyi kısıtlama hakkı (**Right to restrict processing**)
  * Veri taşınabilirliği hakkı (**Right to data portability**)
  * İtiraz etme hakkı (**Right to object**)
  * Otomatik karar verme ve profillemeye ilişkin haklar (**Right in relation to automated decision making and profiling**)

---

## Ortak Kriterler (Common Criteria — ISO/IEC 15408)

* Bilgisayar güvenliği sertifikasyonu için uluslararası standarttır (**ISO/IEC 15408**).
* Üreticilerin ürünleri hakkındaki güvenlik iddialarını değerlendirmek için yapılan testleri kapsar.

### Değerlendirmenin Dört Temel Unsuru (Four Aspects of Evaluation)
1. **TOE (Target of Evaluation — Değerlendirme Hedefi):** Test edilen sistem veya ürün.
2. **ST (Security Target — Güvenlik Hedefi):** TOE'yi ve güvenlik gereksinimlerini tanımlayan dokümantasyon.
3. **PP (Protection Profile — Koruma Profili):** Test edilen ürün türü için standart güvenlik gereksinimleri şablonu.
4. **EAL (Evaluation Assurance Level — Değerlendirme Güvence Seviyesi):** **1'den 7'ye** kadar derecelendirilen güvenlik güvence puanı.

---

## Diğer Yasalar, Standartlar ve Düzenlemeler (Other Laws, Standards and Regulations)

* **RFC 1918:** Özel IP Adresi Standardı (**Private IP Standard** – `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`).
* **RFC 3227:** Adli bilişim kanıtlarını ve verilerini toplama ve depolama kılavuzu (**Collecting and storing data**).
* **CAN-SPAM Yasası (CAN-SPAM Act):** Ticari e-posta pazarlamasını (**Email marketing**) düzenleyen ABD yasası.
* **GLBA (Gramm-Leach-Bliley Act):** Finansal kurumların müşterilerinin kişisel ve finansal bilgilerini korumak için önlem almasını zorunlu kılan ABD yasası.
* **FERPA (Family Educational Rights and Privacy Act):** Öğrenci eğitim kayıtlarının (**Education Records**) gizliliğini koruyan ABD yasası.
