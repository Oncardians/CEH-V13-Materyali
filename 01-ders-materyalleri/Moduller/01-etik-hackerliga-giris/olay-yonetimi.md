# Olay Yönetimi (Incident Management)
![Information Security](/Gorseller/025_incident_management.jpg)

* 📝 Güvenlik olaylarını tanımlama, önceliklendirme ve çözme sürecidir.
* **Temel Hedef:** Sistemi normal çalışma düzenine geri döndürmek ve olası riskleri önlemek için uyarı mekanizmalarını (**alerts**) tetiklemektir.

---

## Olay Müdahale Adımları (Incident Management Steps)

* 📝 *Not: Bu adımlar esnektir; katı ve değişmez bir kural dizisi değildir.*

1. **Olay Ele Alma ve Müdahale Hazırlığı (Preparation for Incident Handling and Response):**
   * Bir olay gerçekleştiğinde nasıl müdahale edileceğinin önceden bilinmesi ve planlanmasıdır.
   * Politikalar (**policies**), eğitimler (**trainings**), araçlar (**tools**) ve kılavuzlar (**guidelines**) bu aşamada hazırlanır.

2. **Tespit ve Analiz (Detection and Analysis):**
   * Ne olduğuna dair derinlemesine analiz yapılır: **Neden, nasıl, nerede ve ne oldu?** (*why, how, where, what*).

3. **Sınıflandırma ve Önceliklendirme (Categorization and Prioritization):**
   * Olayın türüne ve ciddiyetine göre müdahale sırası belirlenir.

4. **Bildirim (Notification):**
   * Olaydan etkilenen ve olaya müdahale etme yetkisine sahip doğru kişilere bildirim yapılır.

5. **Sınırlama / Karantina (Containment):**
   * Gerçekleşmekte olan olayın daha fazla hasara yol açmasını önleme adımıdır.
   * **Örnek:** Etkilenen sistemleri karantinaya (**quarantine**) alıp ağdan izole ettikten sonra ne yapılacağına karar vermek.

6. **Adli İnceleme (Forensic Investigation):**
   * Olayın kök nedenini anlamak için detaylı inceleme yapılır (*Ne oldu, neden oldu?*).

7. **Ortadan Kaldırma / Temizleme (Eradication):**
   * Tehdidi ve zararlı bileşenleri sistemden tamamen silip temizleme aşamasıdır.

8. **Kurtarma / İyileştirme (Recovery):**
   * Sistemi güvenli ve çalışır durumuna geri döndürme sürecidir.

9. **Olay Sonrası Faaliyetler / Çıkarılan Dersler (Post-Incident Activities - Lessons Learnt):**
   * Nihai inceleme ile birlikte yaşanan tüm süreci kayıt altına almak.
   * Gelecekte benzer bir olayın yaşanmasını nasıl önleyebileceğimiz hakkında değerlendirme yapmak.
   * 🤗 **Gerçek Hayat Örneği (Dropbox Vakası):**
     * Dropbox'taki bir geliştirici, kimlik doğrulama (**authentication**) fonksiyonunu her zaman `true` (doğru) dönecek şekilde hatalı kodladı.
     * Bu hata nedeniyle herkes, yalnızca e-posta adresini yazarak istediği kullanıcının hesabına giriş yapabiliyordu.
     * Kod inceleme (**review**) politikaları olmasına rağmen kimse bu hatayı fark etmedi; ancak büyük ihlallere karşı hazır müdahale protokolleri vardı.
     * Durumun kritik olduğu fark edildiği an, büyük hasarı önlemek için servis derhal kapatıldı (**containment**).
     * Ne olduğunu anlamak için adli inceleme başlatıldı ve kurtarma (**recovery**) süreci işletildi; yaşananlar mevcut ve gelecekteki çalışanlar için kayıt altına alınıp belgelendi.

---

## Acil Durum Müdahale Planı (Emergency Response Plan)

* Şirketlerin kurum içinde meydana gelebilecek çeşitli acil durumlara etkili şekilde yanıt vermesine yardımcı olur.
* **Planın İçermesi Gerekenler:**
  * Kiminle iletişime geçileceği (**who to contact**)
  * Acil bir durumda nasıl hareket edileceği (**how to act**)
  * Riskin nasıl azaltılacağı (**how to mitigate risk**)
  * Kayıpları en aza indirmek için hangi kaynakların kullanılacağı (**what resources to use**)

---

## Güvenlik Olayları ve Bilgi Yönetimi (Security Incident and Event Management - SIEM)
![Information Security](/Gorseller/026_incident_management.jpg)

* Ağ donanımları ve uygulamalar tarafından üretilen güvenlik uyarılarının gerçek zamanlı (**real-time**) analizini sağlar.
* Güvenlik Operasyon Merkezi'nin (**SOC**) işlevlerini yerine getirmesine yardımcı olur.
* 📝 **SIM ve SEM kavramlarını birleştirir:**
  * **SIM (Security Information Management - Güvenlik Bilgi Yönetimi):** Günlük (**log**) verilerinin uzun süreli depolanması, analizi ve raporlanması sürecidir.
  * **SEM (Security Event Manager - Güvenlik Olay Yöneticisi):** Gerçek zamanlı izleme, olayların ilişkilendirilmesi (**correlation**), bildirimler ve konsol görünümleri sunar.
* **Örnek:** **Splunk**, en popüler SIEM çözümlerinden biridir.

### SIEM Kullanım Senaryoları (SIEM Use-Cases)
* Anomali tespiti (**Anomaly detection**) sayesinde zero-day saldırılarını, yanlış yapılandırmaları ve siber savaş faaliyetlerini tespit etmeye yardımcı olur.
* Otomatik ayrıştırma (**automatic parsing**), log normalizasyonu ve kategorizasyon sağlar.
* Örüntü tespitini (**pattern detection**) kolaylaştırmak için görselleştirme sunar.
* Gizli, kötü amaçlı iletişimlerin ve şifreli kanalların (**encrypted channels**) tespit edilmesini sağlar.

### SIEM Bileşenleri (SIEM Components)
* **Toplama (Aggregation):** Farklı kaynaklardan gelen log verilerinin bir araya getirilmesi.
* **İlişkilendirme (Correlation):** Ortak niteliklere sahip olayları gruplamak için yapay zeka (**AI**) gibi teknolojilerin kullanılması.
* **Uyarı Verme (Alerting):** İlişkilendirilen olayların otomatik olarak analiz edilip alarm üretilmesi.
* **Gösterge Panelleri (Dashboards):** Anomalilerin görsel olarak kolayca fark edilmesini sağlar.
* **Uyumluluk (Compliance):** Mevcut süreçlere uyum sağlayan denetim raporları üretmek için uyumluluk verilerini toplar.
* **Veri Saklama (Retention):** Ağ ihlalleri genellikle olay gerçekleştikten sonra fark edildiği için adli bilişim incelemelerinde (**forensic investigations**) kritik öneme sahiptir.
* **Adli Analiz (Forensic Analysis):** Belirli kriterlere göre farklı düğümler (**nodes**) ve zaman aralıklarındaki loglar üzerinde arama yapabilme yeteneğidir.

---

## Güvenlik Ekipleri (Security Teams)
![Information Security](/Gorseller/027_incident_management.jpg)
### Güvenlik Operasyon Merkezi (Security Operations Center - SOC)
* Kurum içindeki merkezi güvenlik birimidir.
* Kurumun güvenlik duruşunu (**security posture**) sürekli olarak izler ve iyileştirir.
* Siber güvenlik olaylarını önler, tespit eder, analiz eder ve yanıt verir; görevlerini yerine getirirken **SIEM** araçlarını kullanır.

### Güvenlik Olaylarına Müdahale Ekibi (Security Incident Response Team - SIRT)
* Diğer adları: **CSIRT** (Computer Security Incident Response Team) veya **CERT** (Computer Emergency Response Team).
* Etkili ve hızlı olay müdahalesine (**incident response**) odaklanır.
* Olay müdahale planını geliştirir ve iyileştirir; tehdit istihbaratını (**threat intelligence**) genellikle SOC biriminden alır.
* 💡 **Önemli İpucu:** SIRT ekibi, inceleme ve müdahale sürecine başlarken ilk olarak olayın gerektireceği eforu ve potansiyel etkisini kontrol etmelidir.
* Ulusal düzeyde faaliyet gösteren CERT ekipleri de mevcuttur: ABD'de **US-CERT**, İsveç'te **CERT-SE** ve Türkiye'de **TR-CERT** (USOM).

---

## Kullanıcı Davranış Analizi (User Behavior Analytics - UBA)

* Olası tehditleri ve saldırıları keşfetmek amacıyla kullanıcı davranışlarının izlenmesi sürecidir.
* Kullanıcıların olağan davranış kalıpları gözlemlenip "normal" seviye belirlendikten sonra, sistem yöneticisi bu normalden sapmaları (**deviations**) inceleyebilir.
* **Örnekler:**
  * İç tehditlere (**insider threats**) karşı çalışan davranışlarının izlenmesi.
  * Konuma dayalı oturum açma girişimlerinin (**login attempts based on location**) ve yüksek yetkili hesaplara (**privileged accounts**) erişimlerin takip edilmesi.
