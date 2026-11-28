# WHOIS, Coğrafi Konum ve DNS Sorgulama (WHOIS, GeoIP Location and DNS Interrogation)

* Bunların tamamı kamuya açık kayıtlardır (**public records**); bu bilgilere erişmek yasa dışı değildir.

---

## WHOIS

* Atanmış internet kaynakları (alan adları, IP blokları vb.) hakkında bilgi almak için kullanılan sorgu ve yanıt protokolüdür (**TCP/UDP Port 43**).
* **WHOIS Bilgisi Almak İçin Kullanabileceğiniz Yöntemler:**
  * `whois.net` gibi çeşitli web sitelerini kullanmak.
  * Komut satırını (**command-line**) kullanmak:
    ```bash
    whois cloudarchitecture.io
    ```
* **İki WHOIS Modeli (Two Models):**
  * **Kalın WHOIS (Thick WHOIS):** Belirtilen veri kümesi için tüm kayıt kuruluşlarından (**registrars**) gelen eksiksiz ve ayrıntılı bilgileri içerir.
  * **İnce WHOIS (Thin WHOIS):** Belirtilen veri kümesi hakkında yalnızca sınırlı temel bilgileri içerir.

### WHOIS Sorgu Sonuçları (WHOIS Results)
* **Alan Adı Detayları (Domain Details)**
* **📝 Alan Adı Sahibi Bilgileri (Domain Owner Details):**
  * Sahibinin iletişim bilgilerini içerir.
  * Bir **WHOIS Guard (WHOIS Gizlilik Koruması)** ile gizlenebilir; bu hizmet, alan adı sahibi ile sorgulama yapan kişi arasında bir vekil (**proxy**) görevi görür.
  * E-postalar genellikle yine de gerçek alan adı sahibine yönlendirilir.
  * 💡 **Saldırgan İpucu:** Bu yönlendirme özelliği, gerçek sahibinin kim olduğunu öğrenmek amacıyla sahte oltalama e-postaları (**e-mail phishing**) göndermeye olanak tanır.
* **Alan Adı Kayıt Sunucusu / Firması (Domain Server / Registrar):**
  * Alan adının kime kayıtlı olduğunu gösterir (örneğin `NameCheap.com`, `Gandi.net`).
  * 💡 **Saldırgan İpucu:** Site sahibinin bu kayıt firmasında bir hesabı olabileceği için saldırganlar o platformda parola denemeleri yapabilir.
* **Ağ Aralığı (Net Range):** IP adresi bloğu bilgisi.
* **Alan Adı Bitiş Tarihi (Domain Expiration):**
  * 💡 **Saldırgan İpucu:** Otomatik yenileme (**auto-renewal**) başarısız olursa, bir başkası kötü niyetli faaliyetler için veya alan adını size geri satmak amacıyla alan adını kendi adresine transfer edebilir (**domain drop catching / hijacking**).
* **Oluşturulma ve Son Güncelleme Tarihleri (Creation and Last Update Dates)**

### Bölgesel İnternet Kayıt Kuruluşları (Regional Internet Registries - RIRs)
WHOIS veritabanları beş ana Bölgesel İnternet Kayıt Kuruluşu (**RIR**) tarafından yönetilir:
* **ARIN:** *American Registry for Internet Numbers* (Kuzey Amerika)
* **AFRINIC:** *African Network Information Center* (Afrika)
* **APNIC:** *Asia Pacific Network Information Center* (Asya-Pasifik)
* **RIPE NCC:** *Réseaux IP Européens Network Coordination Centre* (Avrupa, Orta Doğu ve Orta Asya — **Türkiye dahil**)
* **LACNIC:** *Latin American and Caribbean Network Information Center* (Latin Amerika ve Karayipler)
* 🤗 **Bilgi Notu:** Her internet servis sağlayıcısı (**ISP**), hosting şirketi vb. kuruluş, IP adresi bloğu alabilmek için bu beş kayıt kuruluşundan birine üye olmak zorundadır.

---

## IP Coğrafi Konum Tespiti (IP Geolocation)

* Bir hedef hakkında fiziksel konum bilgisi bulmaya yardımcı olur (ülke, şehir, posta kodu, ISP vb.).
* **Doğruluk Payı:** Ülke bilgisi çoğunlukla doğrudur; ancak şehir ve koordinat bilgileri kesin değildir, yaklaşık (**approximated**) değerler verir.
* Sosyal mühendislik (**social engineering**) saldırılarına zemin hazırlar.
* **Örnek Araç:** `GeoIpTool.com`

---

## DNS Sorgulama (DNS Interrogation)

* DNS bölge (**DNS zone**) verileri hakkında bilgi toplama sürecidir (örneğin sunucu türleri, konumları ve ağdaki ana bilgisayarlar hakkında bilgiler).
* **📝 Örnek Komut:**
  ```bash
  host -t a cloudarchitecture.com
  ```
  * **`-t`** parametresi alan adı kayıt türünü (**type of domain record**) belirtir; **`a`** ise **A (Address)** türündeki DNS kayıtlarını getirir.
  * **Örnek Çıktı:**
    ```text
    cloudarchitecture.io has address 13.33.17.159
    cloudarchitecture.io has address 13.33.17.136
    ```
  * *Not:* A kayıtları, hızı ve erişilebilirliği (**availability**) artırmak için (örneğin aynı içeriği birden fazla kıtada barındırırken) birden fazla IP adresi döndürebilir.
* *(Ayrıca bkz. [DNS Numaralandırma](../04-numaralandirma/dns-numaralandirma.md))*

### Ters DNS Sorgulaması (Reverse DNS Lookup)
* A kaydı olarak listelenen IP adreslerinden birini kullanarak alan adını veya sunucu işaretçisini (**PTR**) bulma işlemidir:
  ```bash
  host 13.33.17.159
  ```
  * **Dönen Sonuç:**
    ```text
    159.17.33.13.in-addr.arpa domain name pointer server-13-33-17-159.arn53.r.cloudfront.net.
    ```
* Birden fazla IP adresi aynı alan adına bağlanabileceği gibi, birden fazla alan adı da aynı IP adresine bağlanabilir (paylaşımlı hosting vb.).

### MX Kayıtları (Mail Exchange Records)
* **`-t mx`** parametresi ile sorgulanabilir (`host -t mx domain.com`).
* Hedef kurumun hangi e-posta servisini kullandığını (örneğin Google Workspace, Microsoft 365) açığa çıkarır.
* SMTP istemcisine, teslimat girişimi başarılı olana kadar listedeki ilgili adresleri sırayla denemesini (ve yeniden denemesini) söyleyen bir **tercih numarasına (preference number)** sahiptir.
* **En küçük tercih numarası en yüksek önceliğe sahiptir** (örneğin `10`, `20`'den daha önceliklidir).
* 💡 **Saldırgan İpucu:** Bir hacker kurumun e-posta sağlayıcısını öğrendikten sonra, aynı sağlayıcı üzerinden sahte test hesapları oluşturarak şunları test edebilir:
  * Ne tür içeriklere izin veriliyor?
  * Bir dosya PDF gibi görünecek ama çalıştırılabilir (**executable**) olacak şekilde değiştirilirse filtreden geçiyor mu?
  * Bir e-posta hangi koşullarda istenmeyen (**spam**) veya kötü amaçlı (**malicious**) olarak etiketleniyor?
