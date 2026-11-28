# Arama Motorları ve Çevrimiçi Kaynaklar (Search Engines and Online Resources)

* Hedef kurumun çalışanları, iç ağı (**intranet**), giriş sayfaları (**login pages**) vb. hakkında bilgi toplamak için kullanılır.
* **Başlıca Kaynaklar:** Sosyal ağ siteleri (**social networking sites**) • Kişi arama servisleri (**people search services**) • Uyarı servisleri (**alerting services**) • Finansal servisler (**financial services**) • Hedefin altyapı detaylarını, fiziksel konumunu ve çalışan bilgilerini gösteren iş ilanları siteleri (**job sites**) • Derin ve karanlık ağ (**deep and dark web**).

---

## Google Hacking (Google Dorking)

* Bir dizi özel arama operatörü (**dorks**) kullanarak karmaşık ve hedefli arama sorguları oluşturma tekniğidir.
* 📝 **Pasif keşfin (passive reconnaissance) bir biçimidir.**

### Yaygın Google Dork Operatörleri (Common Dorks)

| Dork | Tanım (Definition) | Örnek (Example) |
| :--- | :--- | :--- |
| **`site`** | Yalnızca belirtilen alan adından (**domain**) sonuç getirir. | `azure site:cloudarchitecture.io` |
| **`inurl`** | Yalnızca URL adresinde aranan sorguyu içeren sayfaları getirir. | `inurl:cloudarchitecture` |
| **`intitle`** | Yalnızca sayfa başlığında (**title**) aranan sorguyu içeren sayfaları getirir. | `intitle:cloud architecture` |
| **`cache`** | Sorgulanan sayfanın Google önbelleğindeki (**cached**) sürümünü gösterir. | `cache:cloudarchitecture.io` |
| **`link`** | Yalnızca sorgulanan URL'ye bağlantı veren sayfaları getirir *(kullanımdan kaldırılmıştır / discontinued)*. | `link:cloudarchitecture.io` |
| **`filetype`** | Yalnızca belirtilen dosya uzantısına (**filetype**) ait sonuçları getirir. | `filetype:sql` |

* 📝 **İpucu:** `metagoofil` aracında da görüldüğü üzere **`filetype`** ve **`site`** operatörlerini bir arada kullanmak çok yaygındır.

### Google Mantıksal Sorgu Operatörleri (Logical Query Operators)

| Operatör | Tanım (Definition) | Örnek (Example) |
| :--- | :--- | :--- |
| **`OR`**, **`\|`** | X veya Y terimlerinden birini içeren sonuçları getirir. | `apple OR microsoft` |
| **`AND`** | Hem X hem de Y ile ilgili sonuçları getirir (Google'da varsayılandır). | `jobs AND gates` |
| **`-`** | Belirli bir terimi veya ifadeyi arama sonuçlarından hariç tutar (**exclude**). | `jobs -apple` |
| **`*`** | Herhangi bir kelime veya ifadeyle eşleşen joker karakterdir (**wildcard**). | `"Google * my life"` → *google changed my life, google runs my life...* |
| **`( )`** | Birden fazla terimi ve operatörü gruplamak için kullanılır. | `(iPad OR iPhone) apple` |

* **Örnek (Parola Dosyası Arama Sorgusu):**
  ```text
  intext:"please change your" password | code | login file:pdf | doc | txt | docx -github
  ```
  * **`intext:`** Web sitesinin metin içeriğinde arama yapar.
  * **`"please change your" password`:** Tırnak işaretleri (**quote marks**) içine alınan ifadenin parça parça değil, **bütün olarak** metinde geçmesi gerektiğini belirtir.
  * **`file:pdf`:** Hangi dosya türünü aradığınızı belirtir (`filetype:` ile aynıdır).
  * **`-github`:** Eksi işareti + kelime yapısı, bu kelimeyi içeren sonuçların listeden çıkarılmasını söyler.
* 💡 **Alternatif Kolay Yol:** Karmaşık sorgular için dork ezberlemek yerine **Google Gelişmiş Arama (Google Advanced Search)** veya **Google Gelişmiş Görsel Arama (Google Advanced Image Search)** arayüzlerini kullanmak daha pratik olabilir.

---

## Google Hacking Araçları (Google Hacking Tools)

### 1. Google Hack Honeypot
* Kendi kaynaklarınıza karşı yapılan kötü niyetli Google hacking sorgularını tespit eder ve kayıt altına alır (**logs**).

### 2. Google Hacking Database (GHDB)
* **Sağladığı Faydalar:**
  * Kullanıcı adları ve parolalar içerenler de dahil olmak üzere çeşitli hassas dosya türlerini bulmanıza yardımcı olur.
  * **VoIP Ayak İzi (VoIP Footprinting):** Örneğin D-Link giriş portallarını içeren sayfaları bulmak için `intitle:"D-Link VoIP Router" "Welcome"` sorgusunu kullanmak.
  * **VPN Ayak İzi (VPN Footprinting):** Örneğin parolaları içeren Cisco VPN yapılandırma dosyalarını bulmak için `filetype:pcf "cisco" "GroupPwd"` sorgusunu kullanmak.
* 💡 **Önemli İpucu:** Bir kez parola listelerine ulaştığınızda, insanlar genellikle benzer parola kalıpları kullandığı için diğer hesapların parolalarını da kolayca tahmin edebilirsiniz.

### 3. Metagoofil
* Hedef web sitelerinde herkese açık olarak bulunan belgelerin (`pdf`, `doc`, `xls`, `ppt` vb.) üst verilerini (**metadata**) çıkarmak için kullanılan açık kaynaklı bir araçtır; web sitesi ayak izi (**website footprinting**) çalışmalarına da yardımcı olur.
* **Çalışma Akışı (Flow):**
  1. Metadata barındırabilecek farklı dosya türleri için `site:` ve `filetype:` operatörlerini birleştirerek Google'ı sorgular.
  2. Bulunan belgeleri diske indirir ve dosyanın üst verilerini çıkarır.
  3. Metadata verilerini ayrıştırmak (**parse**) için farklı kütüphaneler (örneğin **Hachoir**, **pdfminer**) kullanır.

---

## Çevrimiçi Servisler ve Özel Arama Motorları (Online Services)

* Bir alan adını (**domain**) çevrimiçi servislerde aramak size IP adresi, sunucu ve coğrafi konum (**geolocation**) hakkında bazı veriler verir.
* ❗ **Dikkat:** Genel arama sonuçları oldukça hatalı olabilir ve hiçbir doğruluk garantisi sunmaz; kendi doğrulamanızı ve araştırmanızı yapmak her zaman çok daha iyidir.
* **Website Watcher:** Bir web sayfasında değişiklik yapıldığında anında bildirim almanızı sağlar.

### Tersine Görsel Arama (Reverse Image Search)
* Bir görselin orijinal kaynağını ve nerelerde kullanıldığını takip etmenizi sağlar.
* **Örnekler:** Google Image Search • TinEye Reverse Image Search • Yahoo Image Search.

### Video Arama Motorları ve Analiz Araçları (Video Search Engines)
* Hedefle ilgili videoları aramak ve video bilgilerini/üst verilerini çıkarmak için kullanılır.
* **Arama Motorları:** YouTube • Google Videos.
* **Video Analiz Araçları:** YouTube DataViewer • EZGif • VideoReverser.com.

### Meta Arama Motorları (Meta Data Engines)
* İnternetin meta verilerini oluşturmak için diğer arama motorlarını bir arada kullanır; hedef hakkında görseller, videolar, bloglar, haberler ve makaleler gibi daha geniş bilgiler sunabilir.
* **Örnekler:** Startpage • MetaGer.

### FTP Arama Motorları (FTP Search Engines)
* Halka açık FTP sunucularındaki dosyaları aramanızı sağlar; vergi belgeleri, iş stratejileri vb. hassas dosyaları bulmaya yardımcı olabilir.
* **Örnekler:** NAPALM FTP Indexer • Global FTP Search Engine.

### IoT Arama Motorları (IoT Search Engines)
* İnternete bağlı cihazların üretici detaylarını (**manufacturer details**), coğrafi konumunu, IP adresini, ana bilgisayar adını (**hostname**) ve açık portlarını bulmanızı sağlar.
* **Örnekler:** **Shodan**, **Censys** ve **Thingful** *(Ayrıca bkz. [IoT Güvenliği](../18-iot-ve-ot/iot-guvenligi.md))*.
* **Shodan:** Çeşitli filtreler kullanarak internete bağlı belirli IoT cihazlarını (web kameraları, yönlendiriciler, sunucular vb.) bulan çevrimiçi arama motorudur.
  * 📝 Örneğin açık portları aramak için: `port:1433`
* **Censys:** İnternet varlık keşfi (**internet asset discovery** — yani bilinmeyen internet kaynaklarının taranması) sağlar. Adres: `search.censys.io`

### Netcraft
* DNS arama servisi aracılığıyla web'de alan adına (**domain**) göre arama yapmanızı sağlar.
* **Raporladığı Kritik Bilgiler:**
  * Sitenin HTML5 mi yoksa çok sayıda güvenlik açığı barındıran **Flash** mı kullandığı.
  * **`X-Frame-Options` başlığı:** Sitenin bir `iframe` içinde görüntülenmesine izin verilip verilmediği *(eğer izin veriliyorsa, site **clickjacking** gibi oltalama saldırılarına açık hale gelir)*.

### CrimeFlare
* Bir İçerik Dağıtım Ağının (**CDN** – örneğin CloudFlare) arkasındaki gerçek sunucu IP adreslerini bulmanıza yardımcı olur.
* **Nasıl Çalışır?** CDN servisleri, farklı bir IP adresi göstererek sunucuları DDoS saldırılarına ve coğrafi konum tespitine karşı korur. Ancak site sahipleri CDN kullanmaya başlamadan önce genellikle gerçek sunucu IP adreslerini kullanmışlardır; geçmiş **DNS kayıtlarına** bakarak bu gerçek IP adresini bulabilirsiniz.
