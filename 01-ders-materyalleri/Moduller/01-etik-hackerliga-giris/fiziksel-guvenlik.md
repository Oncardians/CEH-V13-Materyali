# Fiziksel Güvenlik (Physical Security)

* Bir kurumun tüm varlıklarının her türlü fiziksel tehdit ve saldırıya karşı korunmasıdır.
* **Sağladığı Faydalar:**
  * Sisteme yetkisiz erişimi önlemek
  * Her türlü veri manipülasyonunu ve hırsızlığını engellemek
  * Sistemi casusluk (**espionage**), hasar ve hırsızlık gibi kötü niyetli faaliyetlere karşı korumak
  * Çalışanları korumak ve sosyal mühendislik (**social engineering**) saldırılarını önlemek

---

## Fiziksel Tehdit Kategorileri (Categories)

* **Doğal veya Çevresel Tehditler (Natural or Environmental Threats):**
  * Örnek: Sel, yangın, deprem, toz.
* **İnsan Kaynaklı Tehditler (Man-Made Threats):**
  * Örnek: Terörizm, savaşlar, patlamalar, çöp karıştırma (**dumpster diving**), hırsızlık ve vandalizm.
  * *(Ayrıca bkz. [Sosyal Mühendislik Türleri](../09-sosyal-muhendislik/sosyal-muhendislik-turleri.md))*

---

## Fiziksel Güvenlik Kontrol Türleri (Types of Physical Security Controls)

### 1. Önleyici Kontroller (Preventive Controls)
* Bir tehdit olayı gerçekleşmeden önce etkisini azaltmak veya önlemek amacıyla uygulanır; yetkisiz girişi engellemek için erişim kontrol mekanizmalarını içerir.
* **Teknik Kontroller (Technical):** Güvenlik duvarları (**firewalls**), kimlik doğrulama sistemleri (**authentication systems**).
* **İdari Kontroller (Administrative):** Güvenlik politikaları (**security policies**).
* **📝 Fiziksel Kontroller (Physical):**
  * **Yangın Söndürücüler (Fire Extinguishers):** Yangın riskine karşı ilk müdahale ekipmanları.
  * **Kapı ve Geçiş Sistemleri (Doors & Gates):**
    * **İnsan Kapanı (Mantrap):** Diğer adlarıyla *air lock*, *sally port* veya *access control vestibule*. İki kapıdan oluşur ve her bir kapının açılması için ayrı bir kimlik doğrulama yöntemi gerektirir (ikinci kapı açılmadan ilki kapanır).
    * **Turnike (Turnstile):** Diğer adlarıyla *turnpike*, *baffle gate* veya *automated gate*. Tek seferde yalnızca bir kişinin geçmesine izin verir, tek yönlü geçişi zorunlu kılabilir ve geçiş için jeton, bilet veya geçiş kartı gerektirebilir (örneğin tren istasyonlarında).
    * **Güvenlik Babası / Mantar Bariyer (Bollard):** Yol trafiğini kontrol etmek ve araçla çarpma/dalma (**ram-raiding** ve **vehicle-ramming**) saldırılarını önlemek için kullanılan sağlam, kısa, dikey direklerdir. *(🤗 Başlangıçta tekneleri iskeleye bağlamak için kullanılmıştır).*
  * **Statik Elektrik Koruması (Static Electricity):**
    * Düşük nem oranı statik elektrik birikmesine neden olabilir; bu durum donanım bileşenlerinde korozyona ve arızaya yol açar.
    * 💡 **Önemli İpucu:** Ortam nem seviyesini **%45 ile %55** arasında tutun.
    * Topraklama sistemleri (**grounding systems**) koruma sağlar; örneğin **antistatik bileklikler** (*antistatic wrist straps*) insan vücudunu uygun şekilde topraklayarak biriken gizli statik elektriğin güvenli bir yere akmasını sağlar.

### 2. Tespit Edici Kontroller (Detective Controls)
* Bir olayın gerçekleştiğini veya gerçekleşmekte olduğunu size bildirmek için kullanılır; inceleme amacıyla ihlalleri ve izinsiz giriş girişimlerini tespit eder.
* **Örnekler:** Denetim izleri ve kayıt tutma (**audit trails and logging**), alarm sistemleri (**alarm systems**), sensörler, video gözetimi (**CCTV / video surveillance**) ve hareket dedektörleri (**motion detectors**).

### 3. Caydırıcı Kontroller (Deterrent Controls)
* Diğer adıyla **deterrence controls** olarak bilinir; davetsiz misafirleri uzak durmaları konusunda uyarır.
* **Örnekler:** *"Köpek var"*, *"Kamera ile izlenmektedir"* veya *"Yalnızca yetkili personel girebilir"* yazılı uyarı levhaları.

### 4. Kurtarma Kontrolleri (Recovery Controls)
* Bir ihlal gerçekleştikten sonra sistemi kalıcı ve normal çalışma durumuna geri döndürmek için kullanılır.
* **Örnekler:** Yedekleme sistemleri (**backup systems**) ve felaket kurtarma (**disaster recovery**) çözümleri.

### 5. Telafi Edici Kontroller (Compensation Controls)
* Saldırıları doğrudan önlemez; diğer tüm kontroller başarısız olduğunda veya devredışı kaldığında her şeyi normale döndürmek amacıyla kullanılır.
* **Örnekler:** Elektrik kesintisi yaşandığında alternatif enerji desteği sağlayan şebeke yedekleri, **jeneratörler** ve **kesintisiz güç kaynakları / bataryalar** (**UPS / batteries**).

---

## Fiziksel Güvenlik Önlemleri (Physical Security Measures)

* Tesis binalarını ve şirket çevresini güvence altına almak (**Secure premises and company surroundings**).
* Resepsiyon / danışma alanını kontrol altında tutmak (**Secure the reception area**).
* Kullanılmadığı zamanlarda sunucuları ve iş istasyonlarını kilitlemek (**Lock servers and workstations**).
* Kullanılmadığında modemler, çıkarılabilir medyalar (USB/disk) ve faks makineleri gibi cihazları kilitlemek.
* Erişim kontrol mekanizmalarını (**access control**) uygulamak.
* Bilgisayar ekipmanlarının bakımını düzenli olarak yapmak.
* Kablo dinlemeyi (**wiretapping**) önlemek.
* Nem ve sıcaklık değerlerini düzenli kontrol ederek ortamı izlemek.
* **Pozitif Basınç (Positive Pressure):** Veri merkezi (**data center**) içerisindeki hava basıncını dışarıdan yüksek tutarak toz ve kir gibi kirleticilerin içeri girmesini engellemek için harika bir yöntemdir.
