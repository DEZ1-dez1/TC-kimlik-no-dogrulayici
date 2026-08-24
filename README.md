# 🆔 T.C. Kimlik Numarası Doğrulama Aracı

![Lisans: MIT](https://img.shields.io/badge/Lisans-MIT-blue.svg)
![PR'lar Açık](https://img.shields.io/badge/PR'lar-kabul_edilir-brightgreen.svg)
![Vanilla JS](https://img.shields.io/badge/JavaScript-ES6+-yellow.svg)

Türkiye Cumhuriyeti vatandaşlarına verilen 11 haneli T.C. Kimlik Numaralarının matematiksel doğrulama algoritmasını çalıştıran, hızlı ve açık kaynaklı web uygulaması.

----

## 📌 Bu Araç Ne İşe Yarar?

Girilmiş olan 11 haneli kimlik numarasının T.C. İçişleri Bakanlığı Nüfus ve Vatandaşlık İşleri (NVİ) tarafından kullanılan matematiksel algoritmayla uyumlu olup olmadığını anında denetler:

1. **Sıfır ile Başlama Kontrolü:** T.C. Kimlik Numarası asla `0` rakamı ile başlayamaz.
2. **10. Hane Algoritması:** 
   - 1, 3, 5, 7 ve 9. hanelerin toplamının 7 katından, 
   - 2, 4, 6 ve 8. hanelerin toplamı çıkarıldığında,
   - Elde edilen sonucun 10'a bölümünden kalan (mod 10) **10. haneyi** vermek zorundadır.
3. **11. Hane Algoritması:** İlk 10 hanenin toplamının 10'a bölümünden kalan (mod 10) **11. haneyi** vermek zorundadır.

---

## ✨ Öne Çıkan Özellikler

- **Anlık Doğrulama:** Yazıldığı anda algoritmik kontrol yapar, buton tıklaması dahi gerektirmez.
- **Sadece Rakam Girişi (Input Guard):** Harf veya özel karakter girilmesini otomatik engeller.
- **%100 Gizlilik ve Güvenlik:** Hiçbir kişisel veri veya kimlik numarası bir sunucuya Gönderilmez, İşlenmez ve Kaydedilmez. Tüm hesaplama kullanıcının kendi tarayıcısında (client-side) gerçekleşir.


