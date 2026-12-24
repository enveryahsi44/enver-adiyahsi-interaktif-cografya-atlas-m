# 🌍 Enver Adıyahşi İnteraktif Coğrafya Atlası

Türkiye'nin beşeri, ekonomik, doğal ve stratejik coğrafya unsurlarını uydu haritası üzerinde etkileşimli olarak görselleştiren web tabanlı dijital atlas uygulamasıdır.

## ✨ Özellikler

* **Uydu Tabanlı İnteraktif Harita:** Esri World Imagery uydu katmanı ve Leaflet.js altyapısı ile akıcı yakınlaştırma, kaydırma ve otomatik odaklanma (`flyToBounds`).
* **4 Farklı Görselleştirme Modu:**
  * **Nokta ve Etki Alanı (`point`):** Şehir bazlı üretim ve kaynak merkezleri için nabız efektli işaretçiler ve etki halkaları.
  * **Rota ve Koridor (`route`):** Boru hatları ve fay hatları için başlangıç/hedef etiketli çok duraklı güzergah çizimleri.
  * **Ticaret Ağı (`trade`):** Merkez üsten (Türkiye) hedef ülkelere veya sınır kapılarına uzanan kesikli akış hatları ve ürün listeleri.
  * **Yoğunluk / Isı Haritası (`heat`):** Nüfus yoğunluğu gibi veriler için ağırlıklandırılmış yarıçap ve opaklık gösterimi.
* **Zengin Bilgi Kartları (Pop-up):** Her işaretçiye tıklandığında detaylı açıklamalar, Wikipedia REST API üzerinden dinamik çekilen görseller, 360° sanal tur ve video bağlantıları açılır.
* **Duyarlı (Responsive) Arayüz:** Masaüstü ve mobil cihazlarla uyumlu, kaydırılabilir kategori sekmeleri ve koyu tema (Dark UI) tasarımı.

## 🗂️ Veri Katmanları ve Kategoriler

Uygulama toplam **11 ana kategori** altında Türkiye ve çevresine ait verileri sunar:

 1. **Tarım:** Buğday, pamuk, mısır, çay ve fındık üretim merkezleri.
 2. **Hayvancılık:** Büyükbaş, küçükbaş ve arıcılık odak illeri.
 3. **Ormancılık:** Kereste/orman ürünleri ve reçine/defne sahaları.
 4. **Madenler:** Bor, krom, bakır ve Beylikova merkezli nadir (değerli) toprak elementleri.
 5. **Enerji:** Petrol rafinerileri (TÜPRAŞ vb.) ve doğal gaz/LNG altyapıları.
 6. **Turizm:** Kıyısal turizm, kış turizmi ve Kapadokya doğa rotası (360° tur ve video destekli).
 7. **UNESCO:** İstanbul Tarihi Alanları, Göbeklitepe, Çatalhöyük, Nemrut Dağı, Pamukkale ve Xanthos-Letoon.
 8. **Boru Hatları:** BTC, Irak-Türkiye, BTE, TANAP, TürkAkım, Mavi Akım, Batı Hattı, İran-Türkiye, Türkiye-Yunanistan, Iğdır-Nahçıvan ve LNG/FSRU terminalleri.
 9. **Fay Hatları:** Kuzey Anadolu (KAF), Doğu Anadolu (DAF) ve Batı Anadolu (BAF) fay sistemleri.
10. **Nüfus:** Metropol alanları ve bölgesel nüfus yoğunluğu dağılımı.
11. **Ticaret Kapıları & Dış Ticaret:** İhracat/ithalat sınır kapıları, limanlar ve 2026 yılı resmi dış ticaret verileri.

## 🛠️ Kullanılan Teknolojiler

* **HTML5 & CSS3:** Özel CSS değişkenleri, Flexbox/Grid düzeni ve animasyonlar.
* **Vanilla JavaScript (ES6+):** Harici bir framework gerektirmeden çalışan modüler veri normalizasyonu ve harita çizim motoru.
* **[Leaflet.js](https://leafletjs.com/) (v1.9.4):** İnteraktif harita yönetimi.
* **[Esri World Imagery](https://www.esri.com/):** Uydu haritası altlığı.
* **Wikipedia REST API:** UNESCO ve enerji/ticaret noktaları için otomatik görsel önizleme desteği.
* **Google Fonts (`Outfit`):** Modern arayüz tipografisi.

## 🚀 Kurulum ve Kullanım

Proje tek bir HTML dosyası (`enver-adiyahsi-interaktif-cografya.html`) içerisinde paketlenmiştir ve herhangi bir derleme (build) adımı gerektirmez.

1. `enver-adiyahsi-interaktif-cografya.html` dosyasını bilgisayarınıza indirin.
2. Dosyaya çift tıklayarak modern bir web tarayıcısında (Chrome, Edge, Firefox, Safari) açın.
3. Harita katmanlarının, yazı tiplerinin ve Wikipedia görsellerinin yüklenebilmesi için **aktif bir internet bağlantısı** olduğundan emin olun.

### Arayüz Kullanımı

* **Üst Menü:** Kategoriler arasında geçiş yapmak için sekmelere tıklayın veya sağ/sol ok butonlarını kullanın.
* **Sol Panel:** Seçili kategoriye ait alt başlıkları inceleyin ve haritada odaklanmak istediğiniz öğeyi seçin.
* **Harita Üzeri:** İşaretçilere veya durak noktalarına tıklayarak detaylı bilgi kartlarını ve dış bağlantıları görüntüleyin.

## 📝 Veri Güncelleme

Yeni bir kategori veya öğe eklemek için HTML dosyası içerisindeki `window.GEOGRAPHY_DATA` nesnesini düzenleyebilirsiniz. Uygulama hem standart formatı (`categories`, `items`, `cities`) hem de Türkçe anahtar kelimeleri (`kategoriler`, `ogeler`, `sehirler`) otomatik olarak tanıyıp haritaya işleyecek şekilde tasarlanmıştır.
