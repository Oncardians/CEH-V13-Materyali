# Risk Yönetimi (Risk Management)
![Information Security](/Gorseller/015_risk_management.jpg)

* Olası riskleri tanımlama, değerlendirme ve bunlara karşı harekete geçme şeklindeki kesintisiz (sürekli) süreçtir.
* ❗📝 Risk yönetimi kontrolleri riskleri azaltır ancak hiç kimse tüm riskleri tamamen ortadan kaldıramaz; hiçbir sistem %100 risksiz değildir.

---

## Temel Kavramlar ve Formüller

### Risk
* Hasar veya kayıp tehdididir.

### Risk Azaltma / Hafifletme (Risk Mitigation)
* Diğer adıyla **risk reduction** olarak bilinir.
* Bir kurumun olası risklere maruz kalma düzeyini düşürmek ve bu risklerin tekrar gerçekleşme olasılığını azaltmak için önlem alma sürecidir.

### 📝 Risk Denklemi (Risk Equation)
* **Formül:** `Risk = Tehdit (Threat) x Zafiyet (Vulnerability) x Varlık (Asset)`
* **Örnek 1:** Ağ çok savunmasız (güvenlik duvarı/firewall yok) ve varlık kritik düzeyde → **Yüksek risk (High risk)**.
* **Örnek 2:** Ağ iyi korunuyor ve varlık kritik düzeyde → **Orta risk (Medium risk)**.

### 📝 Olasılık (Likelihood)
* Bir olayın gerçekleşme ihtimalinin ne kadar yüksek olduğudur.

### 📝 Etki (Impact)
* Bir olayın yol açabileceği zararın tahminidir.

---

## Risk Türleri (Types of Risks)

* **📝 Doğal / Öz Risk (Inherent Risk):** Herhangi bir güvenlik kontrolü uygulanmadan önce var olan risk miktarını temsil eder (ham ve işlenmemiş risk – *raw and untreated risk*).
* **📝 Kalıntı / Artık Risk (Residual Risk):** Güvenlik kontrolleri uygulandıktan ve hesaba katıldıktan sonra geriye kalan risk miktarıdır.
* **Kontrol Riskleri (Control Risks):** İç kontrollerdeki zayıflıklar nedeniyle ortaya çıkan risklerdir.
* **Denetim Riski (Audit Risk):** Bir denetim gerçekleştirilirken hata yapılma riskidir. Üç türü vardır:
  * Kontrol riski (**Control risk**)
  * Tespit riski (**Detection risk**)
  * Doğal risk (**Inherent risk**)
* **Tespit Riski (Detection Risk):** Denetçinin / doğrulayıcının (**verifier**) önemli bir yanlışlığı veya uygunsuzluğu tespit edememesi riskidir.

---

## Risk Seviyesi ve Risk Matrisi (Level of Risk & Risk Matrix)
### Risk Seviyesi (Level of Risk)
* Değerlendirme yapmak amacıyla olayların olası sonuçlarına göre tanımlanır.
* **Risk Seviyesi Denklemi:** `Sonuç (Consequence) x Olasılık (Likelihood)`

| Risk Seviyesi (Risk Level) | Sonuç (Consequence) | Aksiyon (Action) |
| :--- | :--- | :--- |
| **Aşırı / Yüksek (Extreme / High)** | Ciddi tehlike (**Serious danger**) | Riski azaltmak için derhal önlem alınmalıdır. |
| **Orta (Medium)** | Orta düzeyde tehlike (**Medium danger**) | Mümkün olan en kısa sürede önlem alınmalıdır. |
| **Düşük (Low)** | İhmal edilebilir tehlike (**Negligible danger**) | Riski hafifletmek için önleyici tedbirler alınmalıdır. |

### Risk Matrisi (Risk Matrix)
* Risk olasılıklarını ve sonuçlarını görselleştirmek için kullanılır.
* Risk analizinde en sık kullanılan yöntemdir.
* ![Information Security](/Gorseller/risk-matrix.png)

---

## Risk Değerlendirmesi (Risk Assessment)
![Information Security](/Gorseller/017_risk_management.jpg)
* 📝 Riskleri, ciddiyet (**severity**) ve gerçekleşme olasılığına (**likelihood of occurrence**) göre önceliklendirir.
* 📝 İşletmeye olan etkisine göre tehditlerin analizini içerir.
* **Örnek:** **HIPAA** güvenlik riski değerlendirme aracı; HIPAA kurallarında tanımlanan şu alanlara ilişkin riskleri değerlendirmek için kullanılır:
  * İdari önlemler (**Administrative safeguards**)
  * Teknik önlemler (**Technical safeguards**)
  * Fiziksel önlemler (**Physical safeguards**)
* 💡 **Önemli İpucu:** Risk değerlendirmesini yapan kişi (**risk assessor**) güvenilir bir kurum veya yüklenici olmalıdır; çünkü bu kişiler detaylı zafiyet bilgilerine ve güvenlik mimarisi verilerine erişim sağlayacaktır.

---

## Risk Yönetimi Hedefleri (Risk Management Objectives)
![Information Security](/Gorseller/018_risk_management.jpg)
1. Olası riskleri tanımlamak (**Identify the potential risks**).
2. Bu risklerin olası etkilerini belirlemek (**Identify the impacts of those risks**).
3. Risk yönetimi stratejisi ve planı oluşturmak (**Create risk management strategy and plan**).
4. Risklere öncelik atamak (**Assign priorities to risks**).
5. Riskleri analiz etmek (**Analyze the risks**).
6. Riski kontrol altına almak (örneğin eğitim vermek, bir politikayı uygulamak, bir yazılımı değiştirmek vb.).
7. Uzun vadeli (kalıcı) riskler için stratejiler ve planlar geliştirmek.

---

## Risk Yönetimi Aşamaları (Risk Management Phases)
![Information Security](/Gorseller/019_risk_management.jpg)

### 1. 📝 Tanımlama (Identification)
* **Temel Sorular:** Ne? Neden? Sonuçları nelerdir? (*What? Why? Consequences?*)
* **Veri Toplama Faaliyetleri:**
  * Tehdit tanımlama (**Threat identification**)
  * Zafiyet tanımlama (**Vulnerability identification**)
  * Risk kontrol analizi (**Risk control analysis**)
* 🔗 **Ekstra Kaynak:** [NIST SP 800-39 (NIST Cybersecurity Framework)](https://nist.gov)

### 2. Değerlendirme (Assessment)
* Riskin gerçekleşme olasılığı (**Likelihood**) ve yaratacağı etki (**Impact**) analiz edilir.

### 3. İyileştirme / Müdahale (Treatment)
* Riskler önceliklendirilir, sıraya konulur ve belgelenir (**Prioritize, order and document**).
* Riskler, aşağıda yer alan risk yanıt türleri (**risk response types**) aracılığıyla yönetilir.

### 4. İzleme ve Gözden Geçirme (Tracking and Review)
* Doğru aksiyonların alınıp alınmadığından emin olunur.
* **Kontrol Soruları:** Alınan aksiyon güncelliğini yitirdi mi (*obsolete*)? Geliştirilebilir mi? Maliyeti düşürülebilir mi?

---

## Risk Yanıtları (Risk Responses)
![Information Security](/Gorseller/020_risk_management.jpg)
* 📝 **5 temel risk yanıtı şunlardır:** Kaçınma (**Avoid**) • Azaltma (**Mitigate**) • Devretme (**Transfer**) • Kabullenme (**Accept**) • Paylaşma (**Share**)

### 1. Kaçınma (Avoid)
* Riskten tamamen uzak durmak için stratejiyi veya planı değiştirmektir.

### 2. Azaltma / Hafifletme (Mitigate)
* Riski düşürmek için aktif önlem almaktır.
* 💡 **Önemli İpucu:** Tüm riskleri asla tamamen ortadan kaldıramayacağınız için, riski kalıntı riskin (**residual risk**) kabul edilebilir olacağı kadar düşük bir seviyeye indirmelisiniz.

### 3. Devretme / Transfer Etme (Transfer)
* Riski dış kaynak kullanımı (**outsourcing**) veya sigorta yaptırma (**purchasing an insurance**) gibi yöntemlerle başka bir tarafa aktarmaktır.

### 4. Kabullenme (Accept)
* Risk olmadan ilerleme veya kazanç (ödül) olmayacağı düşüncesiyle mevcut riski üstlenmeye karar vermektir.

### 5. Paylaşma (Share)
* Riski birden fazla taraf veya kaynak arasında dağıtmaktır (örneğin, bir güvenlik mimarı işten ayrıldığında hizmetin kesintisiz devam edebilmesi için iki güvenlik mimarı istihdam etmek).

---

## İş Sürekliliği ve Felaket Kurtarma (Business Continuity and Disaster Recovery - BCDR)
![Information Security](/Gorseller/021_risk_management.jpg)
### Risk Değerlendirmesi (Risk Assessment)
* Risk analizi ve iş etki analizinin (**Business Impact Analysis**) hazırlanması sürecidir. *(Ayrıca bkz. Risk Değerlendirmesi)*
* **Örnek:** Felaket kurtarma risk değerlendirmesi (**Disaster recovery risk assessment**);
  * Olası riskleri ve bunların bir kurumun işleyişi üzerindeki etkilerini tanımlar.
  * Hem doğal afetleri hem de insan kaynaklı felaketleri açıklar ve her bir senaryonun gerçekleşme olasılığını tahmin eder.

### İş Etki Analizi (Business Impact Analysis - BIA)
* Bir iş fonksiyonunun kesintiye uğramasının doğuracağı sonuçları öngörür.
* Kurtarma stratejileri geliştirmek için gereken bilgileri toplar ve işler.
* Genellikle **Yıllık Beklenen Kayıp (Annualized Loss Expectancy - ALE)** metriklerini içerir.
* Bir değişikliğin olası sonuçlarını belirlemek veya bir değişikliği gerçekleştirmek için nelerin modifiye edilmesi gerektiğini tahmin etmek amacıyla kullanılmalıdır.
* **📝 İş Değişikliği Etki Analizi (Business Change Impact Analysis):**
  * Yapılacak bir değişikliğin sonuçlarını önceden belirlemenizi sağlar.
  * **Örnek:** Sisteme eklenen yeni bir özellik kaynak yüküne neden olabilir ve sunucunun çökmesine yol açabilir.

### İş Sürekliliği Planı (Business Continuity Plan - BCP)
* Kritik iş süreçlerinin kurtarılmasını ve devamlılığını kapsar.
* **📝 Felaket Kurtarma Planını (Disaster Recovery Plan - DRP) içerir:**
  * Bir kurumun planlanmamış bir olaydan sonra işine nasıl hızla devam edebileceğini tanımlar.
  * Sistemi kurtarmak için ne yapılması gerektiğini adım adım açıklar.

---

## Finansal Risk Metrikleri ve Hesaplamalar
![Information Security](/Gorseller/022_risk_management.jpg)
### Yıllık Beklenen Kayıp (Annualized Loss Expectancy - ALE)
* Bir risk nedeniyle ortaya çıkan kaybın yıllık maliyetidir.
* Risk analizinde ve iş etki analizinde (**BIA**) sıklıkla kullanılır.
* **📝 Formül:** `ALE = ARO (Yıllık Gerçekleşme Oranı) x SLE (Tekil Kayıp Beklentisi)`

### Yıllık Gerçekleşme Oranı (Annual Rate of Occurrence - ARO)
* Bir olayın bir yıl içinde kaç kez gerçekleşmesinin beklendiğini ifade eder.
* **Örnek:** Olay her ay gerçekleşiyorsa `ARO = 12`; her iki yılda bir gerçekleşiyorsa `ARO = 1/2 (0.5)` olur.

### Tekil Kayıp Beklentisi (Single Loss Expectancy - SLE)
* Bir istismar (**exploit**) veya olay sonrasında tek bir varlık için ortaya çıkan toplam kayıp değeridir.
* **Formül:** `SLE (Single Loss Expectancy) = AV (Asset Value) x EF (Exposure Factor)`

### Varlık Değeri (Asset Value - AV)
* Tek bir varlığı yenilemenin veya yerine koymanın ne kadara mal olacağıdır (ürün fiyatları, adam-saat işçilik maliyetleri vb. dahil).

### Maruz Kalma Faktörü (Exposure Factor - EF)
* Tehdit gerçekleştiğinde varlık değerinin yüzde (%) kaçının kaybedileceğini gösterir; genellikle öznel (tahmini) bir değerdir.
* **Örnek:** Bir varlığın değeri (`AV`) **100.000 $** ve bu varlık için Maruz Kalma Faktörü (`EF`) **%25** ise; Tekil Kayıp Beklentisi (`SLE`) `%25 x 100.000 $ = 25.000 $` olarak hesaplanır.

### Toplam Sahip Olma Maliyeti (Total Cost of Ownership - TCO)
* Riski azaltıcı bir güvenlik önleminin (**mitigating safeguard**) uygulanması ve sürdürülmesinin toplam maliyetidir.

### Yatırım Getirisi (Return on Investment - ROI)
* Bir güvenlik önleminin uygulanması sayesinde tasarruf edilen (kurtarılan) para miktarıdır.
* 💡 **Karar Kuralı:** Eğer yıllık Toplam Sahip Olma Maliyeti (**TCO**), Yıllık Beklenen Kayıptan (**ALE**) düşükse (`TCO < ALE`), bu güvenlik önlemi iyi bir yatırımdır; aksi takdirde maliyet açısından verimsiz bir seçimdir.

---

## Tehdit Modelleme (Threat Modeling)
![Information Security](/Gorseller/023_risk_management.jpg)
* Bir uygulamanın ne kadar güvenli olduğunu görmek amacıyla yapılan değerlendirme sürecidir:
  * Tehditleri tanımlar (örneğin **OWASP Top 10** listesi kılavuz olarak kullanılabilir).
  * Uygulama zafiyetlerini keşfeder.
  * Güvenliği iyileştirir (örneğin daha iyi yapılandırma yapmak, kaynak kodu iyileştirmek, şifrelemeyi etkinleştirmek veya uygulamayı tamamen kullanımdan kaldırmak).
* 💡 **Önemli İpucu:** Tehdit modellemesini mümkün olduğunca erken ve sık yapın; örneğin yazılım güvenlik geliştirme yaşam döngüsünün (**SDL**) tasarım (**Design**) aşamasında başlatın.

### Tehdit Modelleme Adımları (Threat Modeling Steps)

1. **Güvenlik Hedeflerini Belirleme (Identify Security Objectives):** Bütünlük (**Integrity**), gizlilik (**Confidentiality**) ve erişilebilirlik (**Availability**) hedeflerinizi netleştirin.
2. **Uygulamaya Genel Bakış (Application Overview):** Uygulamayı ve bileşenlerini (kütüphaneler ve servisler), veri akışlarını (**data flows**) ve güven sınırlarını (**trust boundaries**) kavrayın.
3. **Uygulamayı Bileşenlerine Ayırma (Decompose Application):** Her bir bileşenin ne yaptığını, giriş ve çıkış noktalarını (**entry and exit points**), veri akışlarını ve güven sınırlarını belgeleyin.
4. **Tehditleri Tanımlama (Identify Threats):** Her bir bileşen için ayrı ayrı gerçekleştirilir (örneğin hatalı parola politikası veya güncel olmayan şifreleme kullanımı gibi yanlış yapılandırmalar).
5. **Zafiyetleri Tanımlama (Identify Vulnerabilities):** Zafiyetlerin tespiti, genel değerlendirme ve risklerin önceliklendirilmesi (**prioritization of risks**) ile süreci tamamlayın.

---

## Güvenlik Geliştirme Yaşam Döngüsü (Security Development Lifecycle - SDL)
![Information Security](/Gorseller/024_risk_management.jpg)
* Microsoft tarafından geliştirilen kılavuzlar, en iyi uygulamalar (**best practices**), araçlar ve süreçler bütünüdür.
* Her bir aşamasında farklı güvenlik aksiyonlarının alındığı evrelerden oluşur:

1. **Eğitim (Training):**
   * Geliştiriciler için temel güvenlik eğitimleri (**Core security training for developers**).
2. **Gereksinimler (Requirements):**
   * İstenen güvenlik seviyesinin belirlenmesi (**Setting level of security desired**).
3. **Tasarım (Design):**
   * Tehdit modelleme (**Threat modeling**)
   * Saldırı yüzeyi analizi (**Attack surface analysis**) ve gereksinimleri
4. **Uygulama / Kodlama (Implementation):**
   * Statik kod analizi (**Static analysis**)
   * Güvensiz fonksiyonların devre dışı bırakılması (**Turning off unsafe functions**)
5. **Doğrulama (Verification):**
   * Dinamik analiz (**Dynamic analysis**)
   * Bulanıklaştırma testi (**Fuzz testing**)
   * Saldırı yüzeyi incelemeleri (**Attack surface reviews**)
6. **Yayınlama (Release):**
   * Olay müdahale planı (**Incident response plan**)
   * Nihai güvenlik incelemesi (**Final security review**)
   * Sertifikasyon (**Certification**)
7. **Yanıt / Müdahale (Response):**
   * Ürünlerdeki güvenlik sorunlarının raporlanmasına olanak tanımak (**Allow reporting security problems in products**).
