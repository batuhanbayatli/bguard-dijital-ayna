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

---

## ⚖️ Sorumluluk Reddi

Bu araç yalnızca farkındalık ve eğitim amacıyla hazırlanmıştır; profesyonel güvenlik, hukuk veya teknik danışmanlık yerine geçmez. Gösterilen değerler tarayıcının sunduğu API'lere dayanır ve kesinlik taşımaz.

Geliştirici: Batuhan Bayatlı · Bir bGuard uygulamasıdır.
