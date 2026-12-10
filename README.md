# 🪞 bGuard Dijital Ayna

**Şu an internette senin hakkında neler görünüyor?**

👉 **Canlı Demo:** [https://bguard-dijital-ayna.vercel.app/](https://bguard-dijital-ayna.vercel.app/)

**bGuard Dijital Ayna**, bir web sitesine girdiğiniz anda sizden hiçbir izin istemeden okunabilen verileri, cihaz ve tarayıcı parmak izinizi (browser fingerprinting) ve dijital ayak izinizi sade bir dille gösteren **sunucusuz** bir gizlilik farkındalık aracıdır.

---

## ✨ Neler Yapıyor?

* **🪪 Anlık Kimlik Kartı:** Konum tahmini, işletim sistemi, tarayıcı sürümü, dil, saat dilimi ve ekran çözünürlüğü gibi temel verilerden oluşturulan özet profili gösterir.
* **🧬 Donanım ve Yazılım Parmak İzi:** Çerezleri silseniz dahi değişmeyen Canvas (çizim), WebGL, ses işleme, yüklü yazı tipleri ve matematiksel hesaplama farklarından benzersiz bir parmak izi özeti üretir.
* **😱 Etkileşimli Risk Demoları:**
  * **Canlı Fare Haritası:** Oturum kaydı (session replay) araçlarının fare hareketlerini ve tıklamaları nasıl izlediğini gösterir.
  * **Yazma Ritmi Analizi:** Tuş basım aralıklarından oluşan biyometrik yazma imzasını ölçer.
  * **Otomatik Doldurma (Autofill) Tuzağı:** Görünmez form kutularının tarayıcı otomatik doldurma özelliğiyle nasıl veri okuyabildiğini canlı olarak deneyimler.
* **🧩 Engelleyici ve Sızıntı Testleri:** Reklam/izleyici engelleyici durumunu, WebRTC yerel IP sızıntılarını ve tarayıcı eklenti izlerini kontrol eder.
* **🛠️ Kişiye Özel Önlem Rehberi:** Tarayıcınızdan okunan verilere göre eğitici bir takip edilebilirlik göstergesi sunar ve adım adım uygulanabilir gizlilik önerileri listeler.

---

## 🔒 Gizlilik ve Şeffaflık İlkesi

* **Sıfır Sunucu, Sıfır Kayıt:** bGuard Dijital Ayna'nın bir arka uç (backend) sunucusu yoktur. Hesaplanan hiçbir veri kaydedilmez, depolanmaz veya üçüncü taraflara gönderilmez; tüm analizler yalnızca kendi tarayıcınızda çalışır.
* **Dış İstekler:** Yalnızca tahmini IP konumu ve reklam/izleyici engelleyici testi amacıyla tarayıcınız üzerinden `ipapi.co`, `ipwho.is` ve standart reklam/analiz alan adlarına anlık istek atılır.
* **Tek Dosya Mimarisi:** Harici bir framework veya derleme aracı gerektirmez; saf HTML, CSS ve JavaScript ile tek bir dosya olarak çalışır.

---

## 🚀 Yerelde Çalıştırma

1. `index.html` dosyasını indirin veya depoyu klonlayın:
   ```bash
   git clone https://github.com/batuhanbayatli/bguard-dijital-ayna.git

En doğru test sonuçları (özellikle reklam engelleyici ve eklenti algılama testleri) için dosyayı yerel bir sunucu üzerinden açın:

python -m http.server 8000

Tarayıcınızda http://localhost:8000 adresine gidin.

⚖️ Sorumluluk Reddi

Bu araç yalnızca farkındalık ve eğitim amacıyla hazırlanmıştır; profesyonel güvenlik, hukuk veya teknik danışmanlık yerine geçmez. Gösterilen değerler tarayıcının sunduğu API'lere dayanır ve kesinlik taşımaz.

Geliştirici: Batuhan Bayatlı · Bir bGuard uygulamasıdır.


---

## 📣 2. Sosyal Medya Tanıtım Metinleri

### Seçenek A: Profesyonel & Farkındalık Odaklı (LinkedIn İçin İdeal)

Bir web sitesine girdiğiniz ilk saniyede, sizden hiçbir izin istemeden hakkınızda nelerin okunabildiğini hiç düşündünüz mü? 🪞

Çerezleri silmek artık dijital dünyada görünmez olmak için yeterli değil. Ekran çözünürlüğünüzden yüklü yazı tiplerinize, ekran kartı modelinizden yazma ritminize kadar onlarca küçük sinyal birleşerek size özel bir **tarayıcı parmak izi** oluşturuyor.

Bu süreci teorik anlatmak yerine herkesin kendi tarayıcısında canlı olarak deneyimleyebilmesi için **bGuard Dijital Ayna**'yı yayına aldım. 🔍

**Neler görebilirsiniz?**
* **Anlık Kimlik Kartı:** Bir sitenin saniyeler içinde çıkarabildiği tahmini profiliniz
* **Donanım & Yazılım Parmak İzi:** Çerezlerden bağımsız takip mekanizmaları
* **Canlı Risk Demoları:** Oturum kaydı (fare haritası), yazma ritmi analizi ve görünmez otomatik doldurma (autofill) tuzağı
* **Kişiye Özel Önlem Rehberi:** Tarayıcınızdaki açık noktaları kapatmak için adım adım öneriler

🔒 **Tamamen Şeffaf ve Sunucusuz:** Uygulamanın bir arka uç sunucusu yoktur. Gösterilen hiçbir veri kaydedilmez, depolanmaz veya üçüncü taraflara gönderilmez; her şey yalnızca kendi tarayıcınızda hesaplanır.

Kendi dijital yansımanıza göz atmak için:
👉 https://bguard-dijital-ayna.vercel.app/

#SiberGüvenlik #DijitalGizlilik #VeriGüvenliği #Farkındalık #bGuard #DijitalAyakİzi #InsurTech

---

### Seçenek B: Kısa & Merak Uyandıran (Hızlı Etkileşim Odaklı)

Şu an internette siteler sizi nasıl görüyor? 👀

Çerezleri temizleseniz bile tarayıcınız sizi ele vermeye devam ediyor olabilir. Hangi bilgilerin sizden izin alınmadan okunduğunu ve bunlara karşı neler yapabileceğinizi görmek için **bGuard Dijital Ayna**'yı denediniz mi?

✅ Sıfır sunucu, sıfır kayıt — tüm analiz sadece kendi tarayıcınızda çalışır.
✅ Canlı fare haritası ve gizli form tuzağı demolarıyla riskleri bizzat görün.
✅ Tarayıcınıza özel güvenlik adımlarını anında alın.

Denemek için: https://bguard-dijital-ayna.vercel.app/ 🪞🔒

#Gizlilik #SiberGüvenlik #Teknoloji #bGuard #VeriGizliliği

---

### Seçenek C: Teknik & Ürün Hikayesi Odaklı (Geliştirici Topluluğu İçin)

"Gizlilik farkındalığı, karmaşık ayar menüleriyle değil; kullanıcının neyi paylaştığını bizzat görmesiyle başlar." 💡

Bu yaklaşımla geliştirdiğim **bGuard Dijital Ayna**, hiçbir harici framework veya backend sunucusu kullanmadan, tamamen istemci tarafında (client-side) çalışan tek dosyalık bir gizlilik ve tarayıcı parmak izi (browser fingerprinting) simülasyonu sunuyor.

Uygulama içinde Canvas/WebGL/Audio parmak izi hesaplamalarından WebRTC yerel IP sızıntı kontrollerine, reklam engelleyici tespitinden etkileşimli autofill sızıntı demosuna kadar pek çok mekanizmayı sade bir arayüzle inceleyebilirsiniz.

🔗 Canlı Demo: https://bguard-dijital-ayna.vercel.app/

Geri bildirimlerinizi ve farklı tarayıcılardaki test sonuçlarınızı merakla bekliyorum! 👇

#WebDevelopment #PrivacyByDesign #CyberSecurity #bGuard #BrowserFingerprinting
