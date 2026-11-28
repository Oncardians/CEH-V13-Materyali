# Hackleme Aşamaları (Hacking Stages)

## 1. Keşif / Bilgi Toplama (Reconnaissance)

* Diğer adlarıyla **footprinting**, **fingerprinting** veya **information gathering** olarak bilinir.
* 📝 **Tanım:** Hedef hakkında yapılan ön inceleme veya araştırmadır (*preliminary surveying or research about the target*).
* 📝 Bu adım olmadan bir saldırı başarılı olamayacağı için **ilk ve zorunlu aşamadır**.

---

## 2. Tarama (Scanning)

* Saldırgan, daha teknik taramalar gerçekleştirmek için bir önceki aşamadan elde ettiği bilgileri kullanır.
* Genellikle yönlendiricilerin (**routers**) ve güvenlik duvarlarının (**firewalls**) haritasını çıkarır.
* Port tarayıcılar (**port scanners**), ağ haritalayıcılar (**network mappers**), zafiyet tarayıcılar (**vulnerability scanners**) vb. araçları kullanır.

### Keşif ve Tarama Farkı (Reconnaissance vs Scanning)
* Tarama aşamasında, yeni bilgiler elde etmek için **halihazırda toplanmış olan bilgiler üzerinden** aktif eyleme geçilir.

| Keşif (Reconnaissance) | Tarama (Scanning) |
| :--- | :--- |
| İhtiyacınız olan IP adreslerini bulmak için çevre ağını (**perimeter network**) araştırmak. | Yapılandırmanın ne olduğunu anlamak için örneğin **`nmap`** kullanmak. |
| Hedefe ait e-posta adreslerini toplamak. | Kişisel verileri toplamak için oltalama (**phishing**) kullanmak. |
| Hizmetlerin/sunucuların fiziksel olarak nerede bulunduğunu öğrenmek. | Çöp karıştırma (**dumpster diving**) yapmak. |

---

## 3. Erişim Sağlama (Gaining Access)

* Doğrudan saldırı aşamasıdır (**Attack stage**).
* **Adımları:**
  1. Hedef işletim sistemine (**OS**) veya sistemdeki bir uygulamaya giriş noktası (**entry point**) bulmak.
  2. Saldırıyı gerçekleştirmek için bu giriş noktasını kullanmak.
  3. Sistem veya ağ üzerinde tam kontrol elde etmek için yetki yükseltme (**escalate privileges**) gerçekleştirmek.
* **Örnekler:**
  * Kaba kuvvet (**brute-force**) veya sözlük saldırısı (**dictionary attack**) ile parola kırma
  * Arabellek taşması (**buffer overflow**) zafiyetini istismar etme
  * Oturum ele geçirme (**session hijack**)
  * Hizmet engelleme saldırıları (**DoS attacks**)

---

## 4. Erişimi Sürdürme / Kalıcılık (Maintaining Access)

* Saldırganın sistemi kullanmaya devam edebilmesi için **admin/root** ayrıcalıklarını elinde tutmasıdır.
* Bir sisteme sızdıktan sonra daha fazlasını yapabilmek için yetkilerinizi yükseltmeye (**elevate privileges**) çalışırsınız.
* Bağlantınız kopabileceğinden ve her şeye baştan başlamak zorunda kalmamak için **kalıcı erişim (persistent access)** sağlarsınız.
* Arka kapılar (**backdoors**), kök kullanıcı takımları (**rootkits**) veya Truva atları (**trojans**) yükleyerek diğer hackerların aynı sisteme erişmesini de engelleyebilirsiniz.
* 💡 **İpucu 1:** Size kalıcı erişim sağlayacak ve sistemi daha fazla ele geçirmek için veri toplayacak araçlar (örneğin tuş kaydedici / **keylogger**) yükleyebilirsiniz.
* 💡 **İpucu 2:** Ele geçirilen makineyi bir vekil sunucu (**proxy**) olarak kullanabilirsiniz; böylece tüm izler bu proxy makinesine yönlenir ve yakalanma riskinizi en aza indirmiş olursunuz.
* ❗ **Sızma Testi Uzmanı (Pen-tester) Uyarısı:** Yaptığınız tüm bu kalıcılık işlemlerini mutlaka belgeleyin (**document**); aksi takdirde sistemdeki diğer kişilerin veya ekiplerin başını derde sokabilirsiniz.

---

## 5. İzleri Temizleme (Clearing Tracks)

* Hackerlar kendi faaliyetlerini gizlemek için ellerinden gelen her şeyi yaparlar.
* **Temel Hedef:** Sisteme olan erişimi korurken bu süreçte **fark edilmeden (unnoticed)** kalmaktır.
* *Neden Önemlidir?* Eğer tespit edilirseniz güvenlik açığı derhal yamalanır (**patched**) ve sisteme olan erişiminizi kaybedersiniz.
* Tüm izleri mümkün olduğunca hızlı temizlemek veya mümkünse hiç iz üretmemek hayati önem taşır.
* **Gerçekleştirilen Faaliyetler:**
  * **Günlük (Log) dosyalarındaki belirli kayıtları silmek:** Logların tamamını değil, yalnızca kendi hareketlerinize ait satırları silmelisiniz; aksi takdirde tüm logların boş olması şüphe uyandırır.
  * **Faaliyetleri maskelemek (Masquerade):** Kendi eylemlerinizi meşru sistem aktivitelerine mümkün olduğunca benzer hale getirmek *(örneğin iyi bir keylogger, meşru programların davranışlarını taklit ederek ve onların arkasına gizlenerek kendini maskeler)*.
