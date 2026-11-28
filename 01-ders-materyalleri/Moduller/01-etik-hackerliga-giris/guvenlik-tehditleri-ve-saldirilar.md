# Güvenlik Tehditleri ve Saldırılar (Security Threats and Attacks)

* Bilgi ne kadar değerliyse, tehditler ve bir saldırıya uğrama olasılığı da o kadar yüksektir.

---

## Güvenlik Tehditleri (Security Threats)

* 📝 **Tehdit (Threat):** Sisteme zarar verme potansiyeli taşıyan her türlü durum, eylem veya varlıktır.

### Tehdit Türleri (Types of Threats)
![Information Security](/Gorseller/004_information_security.png)

#### 1. Ağ Tehditleri (Network Threats)
![Information Security](/Gorseller/005_information_security.png)

* **Ağ (Network):** Cihazlar arasında veri alışverişinin gerçekleştiği iletişim kanallarıyla birbirine bağlı cihazlar bütünüdür.
* Saldırgan iletişim kanalına sızarak aktarılan bilgileri çalabilir veya değiştirebilir.
* **Örnekler:**
  * Hizmet engelleme saldırıları (**DoS** - Denial of Service)
  * Parola tabanlı saldırılar (**Password-based attacks**)
  * Ele geçirilmiş anahtar saldırıları (**Compromised-key attacks**), güvenlik duvarı ve IDS saldırıları
  * DNS ve ARP zehirlenmesi (**DNS and ARP poisoning**)
  * Ortadaki adam saldırısı (**MITM** - Man in the Middle)
  * Aldatma / Kimlik taklidi (**Spoofing**)
  * Oturum ele geçirme (**Session hijacking**)
  * Bilgi toplama (**Information gathering**) ve ağ dinleme (**Sniffing**)

#### 2. Sistem / İstemci Tehditleri (Host Threats)
![Information Security](/Gorseller/006_information_security.png)

* Doğrudan bir sistemdeki veya cihazdaki bilgilere erişim sağlamaya çalışan tehditlerdir.
* **Örnekler:**
  * Parola saldırıları (**Password attacks**) ve yetkisiz erişim (**Unauthorized access**)
  * Profilleme (**Profiling**) ve ayak izi toplama (**Footprinting**)
  * Zararlı yazılım saldırıları (**Malware attacks**)
  * Hizmet engelleme saldırıları (**DoS**)
  * Rastgele kod çalıştırma (**Arbitrary code execution**)
  * Yetki yükseltme (**Privilege escalation**)
  * Arka kapı saldırıları (**Backdoor attacks**)
  * Fiziksel güvenlik tehditleri (**Physical security threats**)

#### 3. Uygulama Tehditleri (Application Threats)
![Information Security](/Gorseller/007_information_security.jpg)

* Doğrudan uygulamanın kendi içinde var olan zafiyetlerin istismar edilmesidir.
* Genellikle kötü kodlama pratiklerinden kaynaklanır (örneğin aceleyle yazılan programlarda giriş verilerinin doğrulanmaması – *lack of input validation*).
* Tersine mühendislik (**reverse engineering**) veya deneme-yanılma yoluyla keşfedilebilirler; bakımı zor olan büyük kod tabanlarında daha fazla zafiyet bulunur.
* **Örnekler:**
  * SQL enjeksiyonu (**SQL injection**) ve siteler arası betik çalıştırma (**Cross-Site Scripting - XSS**)
  * Oturum ele geçirme (**Session hijacking**) ve bozuk oturum yönetimi (**Broken session management**)
  * Hatalı giriş doğrulaması (**Improper input validation**)
  * Güvenlik yanlış yapılandırması (**Security misconfiguration**)
  * Bilgi ifşası (**Information disclosure**) ve gizli alan manipülasyonu (**Hidden-field manipulation**)
  * Kriptografi saldırıları (**Cryptography attacks**) ve arabellek taşması (**Buffer overflow**)
  * Oltalama (**Phishing**)

---

## Güvenlik Saldırıları (Security Attacks)
![Information Security](/Gorseller/008_information_security.jpg)

* Diğer adıyla **Siber Saldırı (Cyber Attack)** olarak bilinir.
* Bir sisteme veya ağa yetkisiz erişim sağlama girişimidir; bir tehdidin gerçeğe dönüşmesidir.
* **Saldırı Formülü:** `Saldırı (Attack) = Motivasyon (Motive) + Zafiyet (Vulnerability) + Yöntem (Exploit)`

### Yaygın Saldırı Motivasyonları (Common Motives)
* Her motivasyonun temelinde değerli bilgilere erişme arzusu yatar:
  * İş faaliyetlerinin ve süreçlerinin akışını kesintiye uğratmak
  * Değerli bilgileri çalmak ve veri manipülasyonu yapmak
  * Para ve önemli finansal bilgileri çalmak
  * İntikam almak
  * Fidye talep etmek (**Ransom**)

### Saldırı Türleri (Types of Attacks)
* Bir saldırı gerçekleştirmek için sistemde mutlaka bir zafiyet bulunması gerekir.
* *Temel Kural:* Bir sistemin zafiyetsiz (tamamen güvenli) olduğu asla kanıtlanamaz; ancak zafiyetli (güvensiz) olduğu kanıtlanabilir.

#### 1. İşletim Sistemi Saldırıları (Operating System Attacks)
* ❗ **Kritik Not:** Eğer işletim sistemi (OS) ele geçirilirse, üzerindeki uygulamaları korumanın hiçbir anlamı kalmaz.
* **Yaygın Zafiyetler:**
  * Büyük kod tabanından kaynaklanan yazılım hataları (**Bugs**)
  * Arabellek taşması (**Buffer overflow**)
  * Yamalanmamış işletim sistemleri (**Unpatched OS** – bilinen zafiyetlerin kolayca istismar edilmesine yol açar)
* 🤗 **Gerçek Hayat Örneği:** Microsoft, NSA tarafından geliştirilen **EternalBlue** zafiyeti sızdırılmadan önce yamasını yayınlamıştı. Ancak kullanıcılar sistemlerini güncellemediği için yamalanmamış sistemler önce yüz binlerce bilgisayarı etkileyen **WannaCry** fidye yazılımı, ardından **NotPetya** zararlı yazılımı tarafından başarıyla istismar edildi.
* **Saldırı Yöntemleri:** Ağ protokolü uygulamalarını istismar etme, kimlik doğrulama saldırıları, parola kırma ve dosya sistemi güvenliğini aşma.
* 💡 **İpucu:** Güvenli bir işletim sistemi; mümkün olduğunca sık güncellenen, izlenen ve denetlenen sistemdir. *(Ayrıca bkz. [Banner Yakalama](../03-ag-tarama/banner-yakalama.md))*

#### 2. Yanlış Yapılandırma Saldırıları (Misconfiguration Attacks)
* Saldırganın, güvenliği zayıf yapılandırılmış bir sisteme erişim sağlamasıdır (iş istasyonları, veritabanları, web sunucuları vb. etkilenebilir).
* **Örnekler:**
  * Varsayılan hesapları ve parolaları (**default accounts/passwords**) değiştirmemek.
  * Apache sunucusunu proxy isteklerine açık unutarak DDoS saldırılarına zemin hazırlamak.
* 💡 Bu tür açıklar çoğunlukla otomatik zafiyet tarayıcıları (**automated scanners**) tarafından tespit edilir.

#### 3. Uygulama Düzeyi Saldırıları (Application-Level Attacks)
* İşletim sistemi saldırılarına benzer ancak etki kapsamı çok daha dar olduğu için daha az yıkıcıdır.
* Geliştiricilerin uygulamaları aceleyle yayına alması ve yeterli test yapmaması sonucu ortaya çıkar.
* **Örnekler:** Hassas bilgi ifşası, buffer overflow, SQL injection, XSS, session hijacking, DoS, MITM ve phishing.
* 🤗 **Gerçek Hayat Örneği:** Popüler macOS torrent istemcisi **Transmission**'ın indirildiği sunucu ele geçirildi ve saldırganlar orijinal kurulum dosyasını kendi zararlı yazılımlarıyla değiştirdi.

#### 4. Hazır Kod / Kütüphane Saldırıları (Shrink-Wrap Code Attacks)
* Yazılımın bağımlı olduğu hazır kütüphanelere ve çerçevelere (**frameworks**) yönelik saldırılardır.
* Bir kütüphanede zafiyet bulmak, aynı istismar kodunun (**exploit**) birden fazla uygulamada tekrar kullanılmasına olanak tanır.
* 💡 **İpucu:** Daha olgun, aktif olarak bakımı yapılan, sık güncellenen ve kendini kanıtlamış kütüphaneler kullanın.
* **Örnekler:** Kütüphanedeki bir hata düzeltilmiş olmasına rağmen uygulamanın eski sürümü kullanmaya devam etmesi veya kütüphanelerin hata ayıklama (**debug**) modunda / varsayılan ayarlarla bırakılması.

---

## Saldırı Vektörleri (Attack Vectors)
![Information Security](/Gorseller/009_information_security.jpg)

* **Saldırı Vektörü (Attack Vector):** Saldırganların sistemlere ve ağlara zararlı yük (**payload**) ulaştırmak için kullandığı yöntem veya yoldur.
* **Bulut Bilişim Tehditleri (Cloud Computing Threats):** Veri ihlali ve veri kaybı gibi riskler.
* **IoT Tehditleri:** Genellikle güvensiz cihaz tasarımlarından ve donanım kısıtlamalarından (pil, bellek, işlemci yetersizliği vb.) kaynaklanır.
* **Fidye Yazılımı (Ransomware):** Dosyalarınıza erişimi kısıtlar ve erişimi geri vermek için fidye ödemesi talep eder.
* **Mobil Tehditler (Mobile Threats):** Mobil cihazlara ve uygulamalara yönelik saldırılar.

---

## Gelişmiş Kalıcı Tehditler (Advanced Persistent Threats - APT)

* 📝 Belirli bir kurumu veya hedefi uzun süreli ve sürekli saldırılarla hedef alan gizli tehdit aktörleridir.
* **Bilinen APT Grupları:**
  * **APT 10 (Red Apollo)** – Çin
  * **Equation Group** – ABD
  * **APT 29 (Cozy Bear)** – Rusya
* **APT Kavramının Açılımı:**
  * **Gelişmiş (Advanced):** Belirli kurumlar için özel üretilmiş zararlı yazılımlar ve gelişmiş teknikler kullanır (botnetlerde kullanılan sıradan yazılımların özelleştirilmiş versiyonlarıdır).
  * **Kalıcı (Persistent):** Dış komuta ve kontrol (**C&C**) merkezleriyle uzun süreli gizli erişim sağlar. Fark edilmemek için "düşük ve yavaş" (**low-and-slow**) yöntemini izler; örneğin büyük veriyi tek seferde göndermek yerine küçük parçalara böler ve kullanıcı internete bağlandıkça parça parça sızdırır.
  * **Tehdit (Threat):** Devlet kurumları ve büyük şirketler gibi yüksek değerli hedefleri seçer.
* 🤗 **Gerçek Hayat Örnekleri:**
  * **Sony Pictures Hack:** Yayınlanmamış filmler dahil hassas şirket verilerinin çalınıp torrent sitelerinde yayınlanması.
  * **2020 ABD Federal Hükümet Veri İhlali (SolarWinds):** 18.000'den fazla ABD şirketinin ve devlet kurumunun sızmaya maruz kalması.
* **Yaygın APT Aşamaları:**
  1. Hedefli oltalama (**spear phishing**) gibi bir yöntemle ilk sızmayı gerçekleştirmek.
  2. İç ağdaki sistem zafiyetlerini istismar etmek.
  3. Sistemin veya kritik bölümlerinin kontrolünü ele geçirmek.
  4. Veri sızdırma (**Data exfiltration** – yetkisiz veri transferi) gerçekleştirmek.

---

## Zararlı Yazılımlar ve Ağ Saldırıları (Malware & Network Threats)

### Virüsler ve Solucanlar (Viruses and Worms)
* Her ikisi de dosyalar ve belgeler aracılığıyla sistemde kendini kopyalayabilir (**self-replicate**) ve kısa sürede ağlara yayılabilir.
* **Virüs (Virus):** Aktif hale gelmek için **kullanıcı etkileşimi gerektirir** (örneğin virüs gömülü bir dosyayı çalıştırmak).
* **Solucan (Worm):** Herhangi bir kullanıcı müdahalesine gerek kalmadan **bağımsız olarak ağ üzerinden kendi kendine yayılabilir**.

### Botnet
* 📝 Saldırganların enfekte olmuş cihazları (telefon, bilgisayar, IoT) uzaktan kontrol etmek için kullandığı zombi cihaz ağıdır.
* Saldırganlar bot çalıştıran bu cihazlar üzerinden **DDoS saldırıları** gibi kötü niyetli faaliyetler yürütür.
* Temel nedeni cihazlarda güvenlik yazılımı eksikliği veya güncellemelerin yapılmamasıdır.
* *(Ayrıca bkz. [Zararlı Yazılımlar](../07-zararli-yazilimlar/zararli-yazilimlara-genel-bakis.md) ve [Hizmet Engelleme Saldırıları](../14-web-uygulamalari/hizmet-engelleme-saldirilari.md))*

---

## İçeriden Gelen Saldırılar (Insider Attacks)

## İçeriden Gelen Saldırılar (Insider Attacks)

* Kurum içinde yetkili erişime sahip bir kişi (örneğin memnuniyetsiz bir çalışan veya üçüncü bir tarafça para ödenen bir personel) tarafından gerçekleştirilir.
* Potansiyel riski en yüksek ve savunulması en zor saldırı türlerinden biridir.
* *(Ayrıca bkz. [Sosyal Mühendislik Türleri](../09-sosyal-muhendislik/sosyal-muhendislik-turleri.md))*

### İç Tehdit Türleri (Insider Threat Types)

* **Saf İçerideki (Pure Insider):** Normal erişim haklarına sahip kurum içi çalışan.
* **Yüksek Yetkili İçerideki (Elevated Pure Insider):** Yönetici gibi yüksek erişim yetkilerine sahip çalışan.
* **İç İlişkili Kişi (Insider Associate):** Sınırlı yetkili erişime sahip kişi (örneğin güvenlik görevlisi, temizlik personeli).
* **İç Bağlantılı Kişi (Insider Affiliate):** Bir çalışanın kimlik bilgilerini kullanan eşi, arkadaşı veya müşterisi.
* **Dış Bağlantılı Kişi (Outsider Affiliate):** Kurum dışından tanınmayan ve güvenilmeyen kişi; açık bir erişim kanalını veya çalınmış kimlik bilgilerini kullanarak yetkisiz erişim sağlar.

### İç Saldırılara Karşı Önlemler (Insider Attack Countermeasures)

* Erişimleri kısıtlamak (**Least privilege** – en az ayrıcalık ilkesi)
* Kimin, ne zaman, hangi veriye eriştiğini bilmek için kayıt tutmak (**Logging**)
* Yüksek yetkilere sahip çalışanları aktif olarak izlemek
* Kurum içinde memnuniyetsiz çalışan oluşmasını önlemeye çalışmak
* **Görevler Ayrılığı (Separation / Segregation of Duties):** Kritik bir görevin tamamlanması için birden fazla kişinin onayını veya katılımını zorunlu kılan güvenlik kavramıdır. *(Ayrıca bkz. [Bulut Güvenliği](../19-bulut-bilisim/bulut-guvenligi.md))*

---

## Oltalama (Phishing)

* Kullanıcıları kandırarak hassas bilgilerini ele geçirme yöntemidir.
* *(Ayrıca bkz. [Sosyal Mühendislik Türleri](../09-sosyal-muhendislik/sosyal-muhendislik-turleri.md))*

---

## Web Uygulaması Tehditleri (Web Application Threats)

* Kötü yazılmış kodlardan ve giriş/çıkış verilerinin yeterince doğrulanmamasından (**lack of proper validation of input and output data**) faydalanır.
* **Örnekler:** Arabellek taşmaları (**Buffer overflows**), SQL enjeksiyonları (**SQL injections**), siteler arası betik çalıştırma (**Cross-site scripting - XSS**).
* 💡 Bu tür güvenlik açıklarını tespit etmek için birçok çevrimiçi tarama aracı (**online scanning tools**) mevcuttur.

## Modern Çağ Bilgi Savaşı (Modern Age Information Warfare)
![Information Security](/Gorseller/010_information_security.png)

* Bir rakibe karşı rekabet avantajı elde etmek amacıyla bilgi ve iletişim teknolojilerinin kullanılmasıdır.
* **Kullanılan Dijital Silahlar (Weapons):**
  * Virüsler (**Viruses**), solucanlar (**Worms**), Truva atları (**Trojan horses**)
  * Mantık bombaları (**Logic bombs**), arka kapılar (**Trap doors**)
  * Nano makineler ve mikroplar (**Nano machines and microbes**)
  * Elektronik karıştırma (**Electronic jamming**)
  * Sızma istismar kodları ve araçları (**Penetration exploits and tools**)
* **Gerçek Hayat Örnekleri:**
  * Şirketlerin birbirlerinin teknoloji sırlarını ve patentlerini ele geçirmek için casusluk yapması *(🤗 Diğer adıyla **Endüstriyel Casusluk / Industrial Espionage** olarak bilinir).*
  * Devletlerin, savunma sistemleri gibi kritik konularda istihbarat toplamak için hackerları aracı (**proxy**) olarak kullanarak diğer devletlere karşı casusluk yapması.
  * Ar-Ge (**R&D**) yatırımı yapmadan yeni ürünler üretmek amacıyla tersine mühendislik (**reverse engineering**) yoluyla fikri mülkiyet hırsızlığı yapılması.

### Bilgi Savaşı Kategorileri (Categories)

* **Komuta ve Kontrol Savaşı (Command and Control - C2 Warfare):** Karargahı korurken komuta merkezini devre dışı bırakarak hedefin hareket kabiliyetini ve koordinasyonunu bozmayı amaçlar.
* **İstihbarat Tabanlı Savaş (Intelligence-Based Warfare):** Sistemleri bozmak veya manipüle etmek için sensör tabanlı teknolojilerin kullanılmasıdır.
* **Elektronik Savaş (Electronic Warfare):** Bilgi akışını güçlendirme, bozma veya araya girerek kesme faaliyetleridir.
* **Psikolojik Savaş (Psychological Warfare):** *"Zihinlerini ele geçirin; kalpleri ve ruhları da peşinden gelecektir"* ilkesine dayanır (örneğin propaganda veya korku/terör yayma).
* **Hacker Savaşı (Hacker Warfare):** A hedefi hakkında gizli bilgi toplayıp bunu B tarafına satma veya sızdırma faaliyetidir.
* **Ekonomik Bilgi Savaşı (Economic Information Warfare):** Ekonomik üstünlük sağlamak amacıyla bilgi akışını yönlendirme veya engelleme sürecidir.
* **Siber Savaş (Cyber Warfare):** Sanal kimliklere, kritik altyapılara ve bilgi sistemlerine karşı dijital saldırı araçlarının kullanılmasıdır.

### Bilgi Savaşı Stratejileri (Strategies)

Her bir bilgi savaşı kategorisi şu iki temel stratejiyi barındırabilir:

* **Saldırı Stratejisi (Offensive Strategy):** Rakibe yönelik aktif saldırılar düzenlemektir (örneğin web uygulaması saldırıları, zararlı yazılım saldırıları, sistem hackleme).
* **Savunma Stratejisi (Defensive Strategy):** Saldırılara karşı alınan koruyucu önlemlerdir (örneğin izleme/**monitoring**, uyarı sistemleri/**alerts**, olay müdahale/**response**, tespit/**detection** ve önleme sistemleri/**prevention systems**).

