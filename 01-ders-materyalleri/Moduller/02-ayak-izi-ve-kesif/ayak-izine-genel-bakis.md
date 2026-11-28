# Ayak İzine Genel Bakış (Footprinting Overview)

* Diğer adlarıyla **fingerprinting** veya **reconnaissance** (keşif) olarak bilinir.
* 📝 **Tanım:** Hedef sistem hakkında bilgi toplama sürecidir (örneğin yazılımlar, ağ protokolleri, işletim sistemleri veya donanım cihazları).
* **Nihai Hedef:** Sisteme sızmanın bir yolunu bulmaktır.
* 🤗 **Sektör Notu:** Genellikle şirketlerin kendi veri sızıntılarını kontrol etmek ve dışarıda haklarında hangi verilerin bulunduğunu görmek amacıyla ayrı bir danışmanlık hizmeti olarak satın aldıkları bir çalışmadır.
* *(Ayrıca bkz. [Hackleme Aşamaları - Keşif](../01-etik-hackerliga-giris/hackleme-asamalari.md) ve [Sızma Testi Aşamaları - Bilgi Toplama](../01-etik-hackerliga-giris/sizma-testi-asamalari.md))*

---

## Ayak İzi Türleri (Footprinting Types)

### 1. Pasif Ayak İzi (Passive Footprinting)
* Diğer adlarıyla **passive reconnaissance**, **passive fingerprinting** veya **passive information gathering** olarak bilinir.
* 📝 **Hedefle doğrudan hiçbir temas kurulmaz (No direct contact with target).**
* Tamamen kamuya açık (**publicly available**) bilgilere dayanır ve tespit edilmesi en zor keşif türüdür.
* **Örnekler:**
  * Haberler (**News**) ve iş ilanları (**Job postings** – kullanılan teknolojileri ele verir)
  * **WHOIS** veritabanları ve resmi devlet kayıtları (**Government records**)
  * Belge inceleme (**Document sifting**) ve çöp karıştırma (**Dumpster diving**) *(Ayrıca bkz. [Sosyal Mühendislik Türleri](../09-sosyal-muhendislik/sosyal-muhendislik-turleri.md))*
  * Rekabet analizi (**Competitive analysis**)
  * Arama motoru aramaları (**Browser search**), harita sorgulamaları (**Map lookup**) ve **DNS** sorgulamaları
  * Facebook / Twitter (X) gibi sosyal medya araştırmaları

#### Açık Kaynak İstihbaratı (Open-Source Intelligence - OSINT)
* 📝 Kamuya açık veya açık kaynaklardan elde edilen bilgilerin toplanması ve analiz edilmesi sürecidir.
* ❗ **Önemli Ayrım:** Buradaki "Açık Kaynak" (*Open-source*) teriminin açık kaynaklı yazılımlarla (*open-source software*) veya kolektif zekayla bir ilgisi yoktur; bilginin herkese açık olmasını ifade eder.
* **Kategorileri:** Medya (**media**) • İnternet (**internet**) • Kamuya açık devlet verileri (**public government data**) • Profesyonel ve akademik yayınlar (**professional and academic publications**) • Ticari veriler (**commercial data**) • Gri literatür (**grey literature** – raporlar, teknik bültenler vb.).
* 🔗 **Faydalı OSINT Kaynakları:**
  * [awesome-osint](https://github.com) *(Kapsamlı OSINT araçları listesi)*
  * [OSINT Framework](https://osintframework.com) *(Kategorize edilmiş görsel araç haritası)*

#### Rekabet İstihbaratı (Competitive Intelligence)
* Diğer adıyla **rekabet analizi (competitive analysis)** olarak bilinir; mevcut ve potansiyel rakiplerin güçlü ve zayıf yönlerinin değerlendirilmesidir.
* **Kullanılan Araçlar ve Kaynaklar:**
  * **Trafik İstatistikleri (Traffic statistics):** Alexa *(ve benzeri web trafik analiz araçları)*
  * **Haberler (News):** Google Finance
  * **Şirket Planları ve Finansalları (Company plans/finances):** SEC Info • Experian • Market Watch • Wall Street Monitor • EuroMonitor
  * **Şirket Kökeni ve Gelişimi (Company origins and development):** EDGAR Database • Hoovers • LexisNexis • Business Wire

---

### 2. Aktif Ayak İzi (Active Footprinting)
* Diğer adlarıyla **active reconnaissance**, **active fingerprinting** veya **active information gathering** olarak bilinir.
* 📝 **Hedefle doğrudan temas kurulmasını içerir (Direct contact with target).**
* Günlük (**log**) veya kayıt altına alınabilen işlemler içerdiği için hedefin bu keşif faaliyetinden haberdar olma ihtimali vardır.
* **Örnekler:**
  * Şirket çalışanlarına içecek ısmarlayıp sohbet ederek hangi bilgileri sızdırabileceğinizi görmek.
  * `nmap` ile ağ haritalama (**network mapping**), çevre haritalama (**perimeter mapping**), port tarama (**port scanning**) ve web profilleme (**web profiling**).
  * E-posta takibi (**E-mail tracking**) ve e-posta ile oltalama (**Phishing**) senaryoları.
  * İsim sunucularını (**Name servers**) sorgulama ve DNS bilgilerini çekme (**Extracting DNS information**).
  * Dosya üst verilerini (**File metadata**) inceleme.
  * Sosyal mühendislik (**Social engineering**) ve **Traceroute** analizi.
* 💡 **İpucu 1 (Doğru Sıralama):** Önce kamuya açık tüm verileri toplayarak **pasif ayak izi** ile başlamak, ardından bunları düzenleyip tek bir yerde toplamak çok daha kolay ve güvenlidir. Sonrasında portları, ağları ve olası zafiyetleri yoklamaya başlayarak **aktif ayak izine** geçebilirsiniz.
* 💡 **İpucu 2 (Çalışanlar Üzerinden Keşif):** Bir şirketin çalışanları hakkında daha fazla bilgi edinmek her zaman faydalıdır; onlar aracılığıyla çok daha fazla şey öğrenebilir ve daha geniş erişim elde edebilirsiniz *(örneğin sosyal medya üzerinden iletişime geçip sohbet başlatmak veya LinkedIn'de bir çalışanın katılacağını gördüğünüz konferansa gidip onunla tanışmak)*.

---

## Ayak İziyle Toplanan Bilgiler (Footprinting Information)

* **Ağ Bilgileri (Network Information):**
  * Alan adları (**Domains**) ve alt alan adları (**Subdomains**)
  * IP adresleri (**IP addresses**)
  * **WHOIS** ve **DNS** kayıtları
  * Örneğin **`ike-scan`** aracı kullanılarak tespit edilen VPN güvenlik duvarları (**VPN firewalls**)
* **Sistem Bilgileri (System Information):**
  * Web sunucusu işletim sistemleri (**Web server operating systems**)
  * Sunucu konumları (**Server locations**)
  * Kullanıcı adları (**Users**) ve parolalar (**Passwords**)
* **Kurum Bilgileri (Organization Information):**
  * Çalışan bilgileri (**Employee information**)
  * Kurumun geçmişi (**Organization's background**)
  * Telefon numaraları (**Phone numbers**) ve fiziksel konumlar (**Locations**)

---

## Ayak İzinin Amaçları (Footprinting Objectives)

* **Güvenlik Duruşunu Öğrenmek (Learn Security Posture):** Hedefin genel güvenlik seviyesini analiz etmek.
* **Açıkları Bulmak ve Saldırı Planı Oluşturmak (Find Loopholes & Create an Attack Plan):** Sızma stratejisini şekillendirmek.
* **Odak Alanını Belirlemek (Identify Focus Area):** Hedef alınacak IP adresi aralıklarını daraltmak (**Narrow down the range of IP addresses**).
* **Zafiyetleri Tespit Etmek (Find Vulnerabilities):** Hedefin güvenliğindeki zayıf noktaları ortaya çıkarmak.
* **Ağın Haritasını Çıkarmak (Map the Network):** Saldırı sırasında rehber olarak kullanılmak üzere hedefin ağ yapısının grafiksel bir temsilini oluşturmak.

---

## Ayak İzi Araçları (Footprinting Tools)

* IP konumu (**IP location**), yönlendirme (**routing**), işletme bilgileri, fiziksel adres, telefon numarası, sosyal güvenlik numarası, bir e-postanın ve dosyanın kaynağı, **DNS** ve alan adı (**domain**) gibi bilgileri toplar ve görselleştirir.

### 1. 📝 Maltego
* Açık kaynak istihbaratı (**OSINT**) için geliştirilmiş ticari/özel bir yazılımdır (**Proprietary software**).
* Araştırma ve soruşturma görevleri için veriler arasındaki ilişkileri grafiksel bağlantılarla (**graphical link**) görselleştirir.

### 2. Recon-ng (The Recon-ng Framework)
* Açık kaynaklı web tabanlı keşif (**web-based reconnaissance**) yapmak için kullanılan açık kaynaklı komut satırı (**CLI**) araçları çerçevesidir.

### 3. FOCA (Fingerprinting Organizations with Collected Archives)
* Belgelerdeki üst verileri (**metadata**) ve gizli bilgileri bulmak için kullanılan açık kaynaklı bir araçtır:
  * Arama motorları aracılığıyla veya manuel yükleme yoluyla belgeleri (örneğin **PDF**, **SVG**, DOCX) bulur.
  * Bunları analiz ederek hangi belgelerin aynı ekip tarafından, hangi sunucular/istemciler ve yazılımlar kullanılarak oluşturulduğunu tespit eder.

### 4. Recon-dog
* Kendisini *"Keşif İsviçre Çakısı"* (**Reconnaissance Swiss Army Knife**) olarak tanımlayan açık kaynaklı bir komut satırı (**CLI**) aracıdır.
* Hedefleri standart girdiden (**STDIN** / borulanmış girdi - *piped input*) alabilir ve bunlar üzerinde işlem yapabilir.
* Hedefle hiçbir doğrudan temas kurmadan, tamamen **API'ler** aracılığıyla tüm bilgileri çeken pasif keşif (**passive reconnaissance**) aracıdır.

### 5. Dmitry (DeepMagic Information Gathering Tool)
* Bir web sitesini analiz etmek için kullanılan komut satırı (**CLI**) aracıdır (örneğin: `dmitry https://cloudarchitecture.io`).
* **Yaptığı İşlemler:**
  * IP ve alan adı üzerinde **WHOIS** sorgulaması yapar.
  * **Netcraft** bilgilerini çeker.
  * Alt alan adlarını (**subdomains**) ve e-posta adreslerini arar.
  * **TCP** port taraması gerçekleştirir.
  * Her açık port için servis başlık bilgisini alır (**Grabs banner**).

---

## Ayak İzi Raporları (Footprinting Reports)

### Raporun İçermesi Gereken Temel Bilgiler
* Gerçekleştirilen testlerin ayrıntıları (**Details about the performed tests**)
* Kullanılan teknikler (**Used techniques**)
* Test sonuçları (**Test results**)

### Raporda Ayrıca Yer Alması Gerekenler
* **Zafiyetlerin listesi ve nasıl düzeltilebilecekleri:**
  * *Örnek:* Yönlendirmeye (**forward**) izin verdiğiniz için web sunucusunda yapılan yanlış yapılandırma ve birinin sizin vekil sunucunuzu (**proxy**) yansıtma saldırıları (**reflection attacks**) için kullanması.
  * **Yansıtma Saldırısı (Reflection Attack):** A noktasından B noktasına bir paket gönderirken, DDoS saldırıları amacıyla A'nın sahte bir kaynak IP adresi (**wrong source IP**) vermesi tekniğidir.
* **Bilgi kaynaklarının listesi:** Örneğin DNS, sosyal medya, sosyal mühendislik.
* **Her kaynaktan hangi bilgilerin toplandığının listesi:** Örneğin giriş sayfaları (**login pages**), kullanılan teknolojiler, dosyalar, iletişim bilgileri, GPS konumu, IP adresleri, e-posta sunucuları.
* 🔒 **Gizlilik Notu:** Hazırlanan ayak izi raporları **son derece gizli tutulmalıdır (highly confidential)**.

---

## Karşı Önlemler (Countermeasures)

* **Güvenlik politikalarını uygulamak (Enforcing security policies).**
* **Çalışanları güvenlik tehditleri konusunda eğitmek (Educating employees):** Farkındalığı artırır ve riskleri önemli ölçüde azaltır.
* **Hassas bilgileri şifrelemek (Encrypting sensitive information):**
  * 💡 **Önemli İpucu:** Her yerde uygun ve güçlü şifreleme kullanın.
  * 🤗 *Gerçek Hayat Hatası:* Birçok şirket dış iletişim için şifreli VPN veya proxy kullanırken, iç ağdaki servislerin birbiriyle hiçbir şifreleme olmadan açık iletişim kurmasına izin vermektedir.
* **Gereksiz protokolleri devre dışı bırakmak (Disabling protocols that are not required).**
* **Doğru servis yapılandırması yapmak (Proper service configuration):**
  * Uygulamanın bağımlı olduğu tüm servisleri iki kez kontrol edin.
  * Sonuçlarını tam olarak bilmeden hiçbir yapılandırmayı etkinleştirmeyin veya devre dışı bırakmayın.
* **Kamuya açık alana sızdırılan bilgileri titizlikle incelemek (Scrutinize information released to the public domain):**
  * *Örnek:* Şirketin yeni satın aldığı yönlendiricilerin (**routers**) marka ve modelini sosyal medyada paylaşmak; saldırganın varsayılan router yapılandırmalarını öğrenmesine, o router'ın işletim sistemi imajını edinmesine ve bir sanal makinede (**VM**) saldırı testleri yapmasına olanak tanır.
* **Site önbelleğe almayı ve indekslemeyi sınırlandırmak (Limit site caching):**
  * Arama motorlarına neleri indekslemeleri gerektiğini örneğin **`robots.txt`** dosyası aracılığıyla bildirin:
    ```text
    User-agent: *
    Disallow: /
    ```
    *(Bu kural, tüm arama motoru botları (`User-agent: *`) için sitedeki hiçbir sayfanın indekslenmemesini (`Disallow: /`) sağlar).*
* **Whois Guard (Whois Gizlilik Koruması) kullanmak:** Alan adı kayıt bilgilerindeki kişisel/kurumsal iletişim verilerini gizlemek.
* **Sosyal medyaya erişimi kısıtlamak (Restricting access to social media):** İş ağından çok sayıda harici bağlantıya tıklamak ve şirketin IP adresini dışarıya sızdırmak ekstra güvenlik riski oluşturur.
