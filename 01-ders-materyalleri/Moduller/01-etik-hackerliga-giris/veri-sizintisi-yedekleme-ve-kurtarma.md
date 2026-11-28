# Veri Sızıntısı, Yedekleme ve Kurtarma (Data Leakage, Backup and Recovery)

## Veri Sızıntısı (Data Leakage)

* Herhangi bir kişiden veya sistemden kaynaklanan, hassas bilgilerin her türlü yetkisiz ifşasıdır (**unauthorized disclosure**).
* E-postaları, kötü amaçlı bağlantıları (**malicious links**), cihaz hırsızlığını vb. kapsar.
* **Veri Sızıntısının Yol Açtığı Sonuçlar:**
  * **Güven kaybı (Loss of trust):** Örneğin son yıllarda yaşanan büyük veri sızıntıları nedeniyle devlet kurumlarına olan güvenin azalması.
  * **Kâr kaybı (Loss of profit):** Örneğin Sony'nin filmlerinin vizyona girmeden önce sızdırılması nedeniyle ciddi gelir kaybına uğraması.

### Veri Sızıntısı Tehditleri (Data Leakage Threats)

#### 1. Dış Tehditler (External Threats)
* Endüstriyel/kurumsal casusluk (**corporate espionage**), oltalama (**phishing**), zararlı yazılımlar (**malware**).
* Şirket dış kaynak kullandığında (**outsourcing**) devreye giren iş ortakları ve danışmanlar (kendi çalışanlara kıyasla üzerlerinde daha az gözetim vardır).

#### 2. İç Tehditler (Internal Threats)
* Diğer adıyla **insider threats** olarak bilinir.
* Şirket içi kaynaklara çok daha geniş erişime sahip oldukları için oluşturdukları tehlikeler dış tehditlerden daha büyüktür. *(Ayrıca bkz. [Güvenlik Tehditleri ve Saldırılar - İçeriden Gelen Saldırılar](./guvenlik-tehditleri-ve-saldirilar.md))*
* Veri elde etmek için gizlice dinleme (**eavesdropping**), omuz sörfü (**shoulder surfing**) ve çöp karıştırma (**dumpster diving**) gibi yöntemler kullanılabilir.

---

## Veri Kaybı Önleme (Data Loss Prevention - DLP)

* Kurum dışına paylaşılmaması gereken önemli bilgilerin tanımlanması ve izlenmesi sürecidir.
* İletim halindeki (**in transit**) hassas verileri engelleyebilir, göndericiyi uyarabilir veya yöneticilerin durumu analiz etmesine, müdahale etmesine ve raporlamasına olanak tanır.
* Kurumsal mesajlaşma ve e-posta sistemleri için kritik bir araçtır; farklı veri erişim kontrolü (**data access control**) teknikleri kullanır.
* **Örnek:** Bir e-posta gönderilirken içeriğin dijital parmak izleri (**fingerprints**), veri sınıflandırma etiketleri (**classifications**) ve banka hesap numaraları açısından otomatik olarak taranması.

---

## Veri Yedekleme (Data Backup)

* Halihazırda var olan verilerin bir kopyasının oluşturulması sürecidir.
* Büyük finansal zararlara yol açabilecek veri kaybı ve veri bozulmasına (**data corruption**) karşı koruma sağlar.
* **Yedekleme Olmaması:** Sistemi başta fidye yazılımları (**ransomware**) olmak üzere her türlü siber saldırıya karşı çok daha savunmasız hale getirir.

### Yedekleme Ortamları (Backup Mediums)

#### 1. Manyetik Bantlar (Magnetic Tapes)
* En eski yedekleme biçimidir ve hala birçok büyük kurum tarafından kullanılmaktadır.
* **Veri Saklama Süresi (Retention Time):** ≈ **30 yıl**
* 📝 Banttan herhangi bir veriyi çekmek için, doğru dosyanın depolandığı yere kadar bandı ileri sarmanız gerekir.
* Sistemleri tek seferde tamamen geri yüklemek (**restoring in one go**) için iyidir; ancak artımlı yedeklemeler (**incremental backups**) veya yalnızca birkaç dosyayı depolamak için verimsizdir.
* ❗ Yedeklerin düzgün çalışıp çalışmadığını anlamanın tek yolu, banttan tam bir geri yükleme yapmak ve verilerin doğru geri yüklenip yüklenmediğini kontrol etmektir.

#### 2. Optik Diskler (Optical Disks - CD/DVD/Blu-ray)
* Sabit disklere kıyasla **2 ila 3 kat** daha yavaştır.
* **Veri Saklama Süresi (Retention Time):** ≈ **25 yıl**

#### 3. Sabit Diskler (Hard Disks - HDD)
* Daha ucuzdur ve kolayca erişilebilir.
* Manyetik bantlara göre kararlılığı ve dayanıklılığı daha düşüktür.
* **Veri Saklama Süresi (Retention Time):** ≈ **9–20 yıl**

#### 4. SSD Diskler (Solid State Drives)
* **Flash bellek** veya **thumb-drive** olarak bilinen USB sürücüleri de kapsar.
* Darbelere, sıcaklık değişimlerine ve hatta çamaşır makinesinde yıkanmaya karşı bile dayanıklıdır.
* **Veri Saklama Süresi (Retention Time):** ≈ **10 yıl**

#### 5. Bulut Depolama (Cloud Storage)
* Çok az fiziksel altyapı gerektirir.
* Kararlı ve kesintisiz bir internet bağlantısına bağımlıdır.
* Fiziksel bir yıpranma/saklama süresi sınırı yoktur (**No retention time**); yüksek güvenilirlik (**high reliability**) sunar.

#### 6. SD ve micro-SD Kartlar
* Kapasiteleri düşüktür ve birim maliyetleri yüksektir (**pricy**).
* **Veri Saklama Süresi (Retention Time):** ≈ **10 yıl**

---

## Veri Yedekleme Stratejisi Adımları (Steps of Data Backup Strategy)

### 1. Önemli Verileri Belirleme (Identify Important Data)
* Her şeyi yedeklemek hem çok maliyetli hem de aşırı depolama alanı kapladığı için öncelikli veriler seçilmelidir.

### 2. Uygun Yedekleme Ortamını Seçme (Choose Appropriate Backup Media)
* Güvenilir, sağlam ve tercihen düşük maliyetli ortamlar tercih edilmelidir.
* **Örnek:** Bireysel kullanıcılar için USB bellekler veya taşınabilir medyalar; daha yüksek hız gerektiren şirketler için ise HDD ve SSD diskler.

### 3. Uygun Yedekleme Stratejisini Seçme (Choose the Appropriate Backup Strategy)
* Zamanlama (**scheduling**), yedekleri güncellemek için dosya değişikliklerini izleme (**monitoring file changes**), protokoller ve entegrasyonlar gibi özellikler kontrol edilmelidir.
* **Ücretli ve Ücretsiz Çözümler (Paid vs Free):**
  * **Ücretsiz (Free):** Daha fazla teknik bilgi ve iş gücü gerektirir; tek seferlik eğitim maliyetleri olabilir *(örneğin Linux'ta A noktasından B noktasına yedek almak için bir **cron job** ayarlamak)*.
  * **Ücretli (Paid):** Eğitim ve destek dahil olmak üzere tekrarlayan lisans maliyetleri (**recurring license costs**) bulunur.

### 4. Uygun RAID Seviyelerini Seçme (Choose Appropriate RAID Levels)
* **RAID 1 (Aynalama / Mirroring):**
  * **2 disk** kullanır; A diskine yazılan her şey aynı anda B diskine de yazılır. Disklerden biri arızalanırsa diğeri çalışmaya devam eder.
* **RAID 5 (Parite ile Şeritleme / Striping with Parity):**
  * En az **3 disk** kullanır; A diski arızalanırsa B ve C disklerindeki veriler (ve parite bilgisi) kullanılarak veri yeniden oluşturulabilir (**reconstruct**).
* *Not:* RAID teknolojisi yalnızca yedekleme/yedeklilik için değil, daha hızlı okuma ve yazma (**faster read and writes**) performansı için de kullanılır.
  * **Örnek (RAID 0 / BIG):** Tüm diskler tek bir sürücü gibi görünür ve dosya tüm disklere bölünerek yazılır. İnanılmaz yüksek okuma ve yazma hızları sunar ancak tek bir disk bile arızalanırsa **tüm veriler kaybolur**.

### 5. Uygun Yedekleme Yöntemini Seçme (Choose the Appropriate Backup Method)
* **Soğuk Yedekleme (Cold Backup):** Sistem kullanımda değilken gerçekleştirilir (örneğin geceleri veya hafta sonları).
* **Sıcak Yedekleme (Hot Backup):** Sistem aktif olarak kullanılırken gerçek zamanlı gerçekleştirilir *(örneğin bir belge yazarken elektrik kesilse bile son halinin kaydedilmiş olması)*.
* **Ilık Yedekleme (Warm Backup):** İki yöntemin hibrit halidir; sistem kullanımda iken periyodik yedekler alınır ancak sıcak yedeklemeye kıyasla daha uzun bir zaman aralığındaki veriyi kaybetme riski vardır.

### 6. Uygun Yedekleme Konumlarını Seçme (Choose the Appropriate Backup Locations)
* **Yerinde (On-site):** Sunucularla aynı bina veya oda içerisinde tutulur. Diğer sunucularla aynı tür risklere açıktır; bir güvenlik ihlali, yangın veya deprem durumunda tüm veriler yok olabilir.
* **Tesis Dışı (Off-site):** Yedekleme işlemi uzaktaki farklı bir fiziksel konumda gerçekleştirilir.
* **Bulut (Cloud):**
  * **En güvenli seçenektir:** Veri kaybının yaşanmadığı, elektrik, donanım veya bakım maliyeti gerektirmeyen en uygun maliyetli ve güvenli yöntemdir.
  * Aynı bina içinde, aynı veri merkezindeki farklı binalarda veya dünyanın farklı coğrafi bölgelerinde (**different regions**) çoğaltılabilir (**replicated**).
  * *Dikkat:* Gizlilik ve güven endişeleri oluşturabileceği için buluta gönderilen veriler **mutlaka şifrelenmelidir (encrypt)**.

### 7. Yedekleme Türünü Seçme (Choose the Backup Type)
* **Tam Yedekleme (Full Backup):** Maliyetlidir ve zaman alır; sistemdeki her şey eksiksiz yedeklenir.
* **Artımlı Yedekleme (Incremental Backup):** Bir önceki yedeklemeden bu yana yalnızca değişen verileri yedekler. Geri yükleme (**restore**) yaparken, ilk tam yedeklemeden itibaren sırayla alınan tüm artımlı yedekleri geri yüklemeniz gerekir.
* **Fark Yedeklemesi (Differential Backup):** Her yedeklemede, ilk alınan tam yedeklemeden (**initial full backup**) bu yana oluşan tüm farkları yedekler. Geri yükleme süresi daha hızlıdır; yalnızca ilk tam yedeğe ve en son alınan fark yedeğine ihtiyacınız vardır.
* *İdeal Çözüm:* Tüm bu yöntemlerin kurum ihtiyaçlarına göre bir arada kullanıldığı hibrit bir yapıdır.

### 8. Kurtarma Testi Gerçekleştirme (Perform a Recovery Test)
* Kaybolan verileri gerçekten kurtarabildiğinizden emin olmak için yılda iki kez gibi düzenli aralıklarla **Felaket Kurtarma (DR) testleri** yapın.
* **Kurtarma Tatbikatı (Recovery Drill):**
  1. Veri katmanı kesintisini simüle etme (**Simulating data tier outage**)
  2. Verileri geri yükleme / kurtarma (**Recovering**)
  3. Kurtarma sonrasında uygulama bütünlüğünü doğrulama (**Validate application integrity post recovery**)

---

## Veri Kurtarma (Data Recovery)

* Kaybolan veya erişilemeyen verilerin geri getirilmesi sürecidir.
* **Veri Kaybı Nedenleri (Reasons):**
  * Kazara kayıplar (örneğin doğal afetler, verilerin bozulması/**corrupted data**)
  * Kasıtlı olarak yok etme (**intentionally destroyed**)
* **DR** kısaltması **"Disaster Recovery" (Felaket Kurtarma)** anlamına gelir.
* Verilerin büyük çoğunluğu kurtarılabilir; ancak yedeklenen verinin kendisi bozulmuşsa (**corrupt**) kurtarma işlemi başarısız olabilir.
