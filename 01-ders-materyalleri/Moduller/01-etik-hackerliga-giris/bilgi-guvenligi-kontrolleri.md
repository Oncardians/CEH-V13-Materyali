# Bilgi Güvenliği Kontrollerine Genel Bakış (Information Security Controls Overview)

## Bilgi Güvencesi (Information Assurance - IA)
![Information Security](/Gorseller/011_information_security.jpg)

* Bilginin kullanımı, depolanması, işlenmesi ve aktarımı sırasında şu temel ilkelerin korunması sürecidir:
  * **Bütünlük (Integrity):** Verinin A noktasından B noktasına giderken müdahaleye uğramaması (örneğin fiziksel erişimin kısıtlanması).
  * **Erişilebilirlik (Availability):** Verinin ihtiyaç duyan yetkili kişiler için her an ulaşılabilir olması (örneğin borsa sistemleri).
  * **Gizlilik (Confidentiality):** Veri sızıntısının olmaması (örneğin güvenlik politikalarının yürürlükte olmasını sağlamak).
  * **Özgünlük / Doğrulanabilirlik (Authenticity):** Bir kaynağa yalnızca yetkili olan kişilerin erişebilmesi.
  * **İnkar Edememe (Non-repudiation):** Bir eylem gerçekleştirildiğinde kişinin "bunu ben yapmadım" diyememesi (örneğin dijital imzalar, günlük/log dosyaları, kamera kayıtları).

### Bilgi Güvencesini Sağlama Süreçleri (Processes to Achieve IA)
1. Güvenlik politikaları (**Security policies**) oluşturmak.
2. Ağ ve kullanıcı kimlik doğrulama stratejisi (**Network and user authentication strategy**) belirlemek.
3. Sızma testleri (**Pen-testing**) gibi yöntemlerle zafiyet ve tehditleri tespit etmek.
4. Sistemdeki sorunları ve kaynak gereksinimlerini belirlemek.
5. Belirlenen gereksinimler için plan ve mimari tasarlamak.
6. Zafiyetleri bulup gidermek amacıyla sertifikasyon ve akreditasyon (**Certification and accreditation**) süreçlerini işletmek.
7. Çalışanlara düzenli güvenlik eğitimleri (**Training for employees**) vermek.

---

## Kontrol Türleri (Types of Control)
![Information Security](/Gorseller/012_information_security.jpg)
### Türüne Göre Kontroller (By Type)
* **Fiziksel Kontroller (Physical Controls):** Çitler, kapılar, kilitler ve yangın söndürücüler gibi somut güvenlik önlemleri.
* **Teknik Kontroller (Technical / Logical Controls):** Mantıksal kontroller olarak da bilinir (örneğin güvenlik belirteçleri/**security tokens**, şifreleme, güvenlik duvarları).
* **İdari Kontroller (Administrative Controls):** Güvenlik politikaları, prosedürler ve iş sürekliliği planları (**continuity of operations plans**) gibi yönetimsel önlemler.

### İşlevine Göre Kontroller (By Function)
* **Önleyici Kontroller (Preventative Controls):** Tehdidin sistemdeki zayıflıkla temas etmesini en baştan engeller (örneğin kimlik doğrulama/**authentication**, **IPSec** gibi şifreleme protokolleri).
* **Tespit Edici Kontroller (Detective Controls):** Bir olay gerçekleştikten sonra durumu fark etmek için kullanılır (örneğin denetimler/**audits**, alarm zilleri, uyarı sistemleri/**alerts**).
* **Düzeltici Kontroller (Corrective Controls):** Tespit edici kontroller bir sorun bulduktan sonra sistemi eski haline getirmek için devreye alınır (örneğin yedeklemeler/**backups** ve geri yükleme/**restore**).

---

## Bilgi Güvenliği Yönetim Programı ve Mimarisi
![Information Security](/Gorseller/013_information_security.jpg)
### Bilgi Güvenliği Yönetim Programı (Information Security Management Program)
* Kurumun hassas bilgilerini korumak için yürüttüğü tüm faaliyetler bütünüdür.
* **Kapsamı:** Güvenlik politikaları, kurallar, standartlar, iş dayanıklılığı (**business resilience**), eğitim ve farkındalık, güvenlik metrikleri ve raporlama.

### Kurumsal Bilgi Güvenliği Mimarisi (Enterprise Information Security Architecture - EISA)
* Kurumun yapısını ve davranışlarını güvenlik, süreçler ve çalışanlar açısından düzenler; gereksinimleri, süreçleri, ilkeleri ve modelleri içerir.
* **Temel Hedefleri (Goals):**
  * Kurum ağının gerçek zamanlı izlenmesi (**Real-time monitoring**)
  * Güvenlik ihlallerinin tespiti ve kurtarma (**Security breach detection and recovery**)
  * Güvenlik yatırımlarının maliyet etkinliğini (**cost efficiency**) sağlamak
  * Politikalar ve eğitimlerle IT departmanının düzgün çalışmasına yardımcı olmak
  * IT varlıklarının risk değerlendirmesini (**Risk assessment**) yapmak

### Güvenlik Yönetim Çerçevesi (Security Management Framework)
* Herhangi bir sistemin risklerini azaltmak için kullanılan yapıdır.
* *Temel Kural:* Riskler asla sıfıra indirilemez ancak mümkün olduğunca azaltılmalıdır.
* Politikalar (**policies**), prosedürler (**procedures**), kılavuzlar (**guidelines**) ve standartların (**standards**) birleşiminden oluşur.

---

## Derinlemesine Savunma (Defense in Depth)
![Information Security](/Gorseller/014_information_security.jpg)
* 📝 Koruma sağlamak için birden fazla güvenlik katmanının bir arada kullanılmasıdır *(bir kule savunma oyunu / tower defense mantığı gibi düşünülebilir)*.
* Bir güvenlik kontrolü başarısız olduğunda veya bir zafiyet istismar edildiğinde yedeklilik (**redundancy**) ve ek koruma sağlar.

### Savunma Katmanları (Layers - Dıştan İçe Doğru)
1. **Politikalar, Prosedürler ve Farkındalık (Policies, Procedures, Awareness):** Veri sınıflandırma, risk yönetimi, kod incelemeleri (**code reviews**), çalışan eğitimleri.
2. **Fiziksel Güvenlik (Physical Security):** Kimlik kartları, CCTV kameralar, çitler.
   * *Not:* Sunucu odasındaki bakım panoları korunmalıdır; okul ve üniversite gibi açık alanlarda fiziksel güvenlik sağlamak daha zordur.
3. **Çevre Güvenliği (Perimeter):** İç ağın önünde yer alan ve gelen/giden trafiğin filtrelendiği katmandır (şifreleme, kimlik doğrulama, sınır güvenlik duvarları).
4. **İç Ağ (Internal Network):** Ağ bölümleme (**network zoning** / VLAN), iç güvenlik duvarları.
5. **İstemci / Sunucu (Host):** Ağ bağlantısı olan tekil cihazlardır (sunucular, kişisel bilgisayarlar). Antivirüs yamaları ve güvenlik güncellemeleri bu katmanda yer alır.
6. **Hizmetler ve Uygulamalar (Services / Applications):** Sunucular üzerinde çalışan uygulamalardır. Denetim günlükleri (**audit logs**), kimlik doğrulama (**authentication**), yetkilendirme (**authorization**) ve güvenli kodlama pratikleri uygulanır.
7. **Veri (Data):** En içteki ve en kritik katmandır; yedeklemeler (**backups**) ve veri şifreleme (**encryption**) ile korunur.

