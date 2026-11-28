# Tehdit İstihbaratı ve Adli Bilişim (Threat Intelligence and Forensics)

## Siber Ölüm Zinciri (Cyber Kill Chain)

* Siber sızma (**cyber intrusion**) faaliyetlerini tanımlamak ve önlemek amacıyla geliştirilmiş bir çerçevedir (**framework**).
* **Lockheed Martin** tarafından geliştirilmiştir.
* Düşmanların (saldırganların) hedeflerine ulaşmak için tamamlamaları gereken aşamaları tanımlar.
* 🤗 **Askeri Kökeni:** Şu adımlardan oluşan askeri ölüm zinciri (*military kill chain*) konseptine dayanır: Hedef tespiti (**target identification**) • Hedefe kuvvet gönderme kararı (**force dispatch to target decision**) • Hedefe saldırı emri (**order to attack the target**) • Hedefin imhası (**destruction of the target**).
* 🤗 **Eleştiriler:** Bu modelin yalnızca ağ çevresini (**perimeter**) savunduğu ve içeriden gelen tehditler (**insider threats**) için uygun bir model olmadığı yönünde eleştiriler bulunmaktadır.
* **Örnek Vaka:** *2013 Target Veri İhlalinin "Kill Chain" Analizi* (*A "Kill Chain" Analysis of the 2013 Target Data Breach*).

### Siber Ölüm Zinciri Adımları (Cyber Kill Chain Steps)

* ❗ *Not: Farklı kurumlar farklı tehditleri modellemek için kendi ölüm zincirlerini oluşturduğundan, bu adımlar her kurumda birebir aynı değildir.*

1. **Keşif (Reconnaissance):**
   * Hedef hakkında mümkün olduğunca fazla bilgi toplama aşamasıdır (örneğin e-posta adreslerini toplama, konferans bilgilerini araştırma vb.).
   * *(Ayrıca bkz. [Ayak İzine Genel Bakış](../02-ayak-izi-ve-kesif/ayak-izine-genel-bakis.md))*

2. **Silahlandırma (Weaponization):**
   * Sisteme erişim sağlamak amacıyla istismar edilecek zafiyetleri belirlemek için toplanan verilerin analiz edilmesi ve saldırı paketinin hazırlanmasıdır (örneğin toplanan verilere dayalı özel bir oltalama/**phishing** kampanyası veya zararlı yük oluşturma).

3. **Teslimat (Delivery):**
   * Silahlandırılmış saldırı paketinin e-posta, web, USB vb. yollarla kurbana ulaştırılmasıdır.
   * Hedef kurum tarafından uygulanan savunma stratejilerinin etkinliğini ölçmek için kritik bir aşamadır (örneğin oltalama e-postalarının gönderilmesi).

4. **İstismar (Exploitation):**
   * Kurbanın sistemi üzerinde zararlı kodun çalıştırılmasıdır (örneğin rastgele kod çalıştırma/**arbitrary code execution**, kimlik doğrulama ve yetkilendirme saldırıları).

5. **Kurulum (Installation):**
   * Varlık (hedef sistem) üzerine zararlı yazılımın (**malware**) kurulmasıdır (örneğin uzaktan erişim elde etmek ve ağda kalıcılık/**maintain access** sağlamak için arka kapı/**backdoor** yerleştirilmesi).

6. **Komuta ve Kontrol (Command and Control - C2):**
   * Kurbanın uzaktan manipüle edilmesine ve istismar edilmesine olanak tanır.
   * Kurban ile saldırgan arasında çift yönlü iletişim (**two-way communication**) kurularak gerçekleştirilir; deliller genellikle şifreleme teknikleri kullanılarak gizlenir.

7. **Hedefler Üzerinde Eylem (Actions on Objectives):**
   * Sisteme tam erişim sağlayan saldırganların asıl hedeflerini gerçekleştirdiği son aşamadır (örneğin ağı kesintiye uğratmak veya gizli verilere erişip sızdırmak).

### Savunma Eylem Planları (Defensive Courses of Action - 6D)

* **Tespit Et (Detect):** Bir saldırganın sistem etrafında keşif yapıp yapmadığını belirlemek.
* **Engelle / Reddet (Deny):** Bilgi ifşasını ve yetkisiz erişimi önlemek.
* **Kesintiye Uğrat (Disrupt):** Saldırgana doğru giden dış trafiği (**outbound traffic**) durdurmak veya yönünü değiştirmek.
* **Zayıflat (Degrade):** Komuta ve kontrol (**C2**) altyapısına karşı saldırı düzenleyerek etkisini azaltmak.
* **Aldat (Deceive):** Sahte yanıtlar veya bal küpleriyle komuta ve kontrol mekanizmasına müdahale etmek.
* **Sınırla / Karantinaya Al (Contain):** Ağ bölümleme (**network segmentation**) değişiklikleri yaparak saldırının yayılmasını durdurmak.

---

## Tehdit Tanımlama (Threat Identification)

### Taktikler, Teknikler ve Prosedürler (Tactics, Techniques, and Procedures - TTPs)

* Terörizm ve siber güvenlik çalışmalarında kullanılan temel bir kavramdır.
* Tehdit aktörlerinin (**threat actors** = kötü niyetli kişilerin) davranış kalıplarını tanımlar.
* **Sağladığı Faydalar:**
  * Tehdit tahmini ve tespiti için karşı istihbarata (**counterintelligence**) yardımcı olur.
  * Savunma mekanizmalarının uygulanmasını kolaylaştırır.
  * Tehdit aktörlerinin (örneğin **APT gruplarının**) profilinin çıkarılmasını sağlar.
* **Gerçek Hayat Örneği:** NSA'in TTP analizine göre, 2020 ABD federal hükümeti veri ihlalinde kullanılan TTP, tek oturum açma (**SSO**) altyapısına saldırmak amacıyla **SAML belirteçlerinin (SAML tokens)** çalınmasıydı.
* 🔗 **Ekstra Kaynak:** [NIST Special Publication 800-150 / 800-159](https://nist.gov)

#### 1. Taktikler (Tactics)
* Bazı kaynaklarda kısaltmada "araçlar" (**tools**) olarak da anılır.
* Saldırgan davranışının **en üst düzey (genel) tanımıdır**; saldırganın baştan sona nasıl saldırdığını açıklar.
* **Örnekler:**
  * Bilgi toplama biçimi (örneğin açık kaynak istihbaratı/**OSINT**, sosyal mühendislik/**social engineering**).
  * İlk sızma (**initial compromise**) biçimi (örneğin araçlar, zero-day zafiyetleri, gizleme/karmaşıklaştırma/**obfuscation** yöntemleri).

#### 2. Teknikler (Techniques)
* Bir saldırgan tarafından kullanılan **teknik yöntemlerdir**; belirli bir taktik bağlamında davranışın daha ayrıntılı bir tanımını sunar.
* **Örnekler:**
  * Erken aşamalarda sosyal mühendislik teknikleri kullanmak.
  * Orta aşamalarda istismar araçları (**exploit tools**) çalıştırmak.
  * İleri aşamalarda izleri gizlemek (**cover tracks**) amacıyla günlük kayıtlarını (**logs**) temizleyen yazılım araçları kullanmak.

#### 3. Prosedürler (Procedures)
* Bir teknik bağlamında **en alt düzey, son derece ayrıntılı** açıklamadır; saldırganlar tarafından gerçekleştirilen eylemler dizisidir (**sequence of actions**).
* **Örnek:** Bir tehdit aktörünün önce hedef şirketin kurumsal e-posta adreslerini toplaması ve ardından bu listeye yönelik hedefli oltalama (**spear phishing**) kampanyası başlatması.

---

### Düşman Davranışları (Adversary Behaviors)

* Saldırganın kurban ağına sızmak ve içeride ilerlemek için kullandığı yöntem veya tekniklerdir.
* **Örnekler:** **PowerShell** kullanımı, **DNS Tünelleme (DNS Tunneling)**, **Web Shell** yerleştirme vb.

---

## Uzlaşma / İhlal Göstergeleri (Indicators of Compromise - IoCs)

* Bir bilgisayara veya ağa yetkisiz sızma (**computer intrusion**) gerçekleştiğini yüksek güvenilirlikle gösteren gözlemlenmiş adli bulgulardır (**artifacts**).
* **4 temel kategorisi vardır:**

### 1. E-posta Göstergeleri (Email Indicators)
* Gönderenin e-posta adresi (**sender's email address**), konu başlığı (**subject**), ekler (**attachment**) ve içerikteki bağlantılar (**links**).

### 2. Ağ Göstergeleri (Network Indicators)
* URL'ler, alan adları (**domain names**), IP adresleri ve olağandışı DNS istekleri (**unusual DNS requests**).

### 3. Sistem / İstemci Tabanlı Göstergeler (Host-Based Indicators)
* Dosya adları (**filenames**), dosya özet değerleri (**file hashes** – MD5, SHA-256), kayıt defteri anahtarları (**registry keys**), DLL dosyaları (**DLLs**) ve **mutex** nesneleri.

### 4. Davranışsal Göstergeler (Behavioral Indicators)
* Bellek içi kod enjeksiyonu (**memory code injection**), uzaktan komut çalıştırma (**remote command execution**) ve bir ofis belgesinin arka planda **PowerShell betiği (script)** çalıştırması.
