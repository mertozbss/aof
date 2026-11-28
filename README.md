# AÖF Sınav Hazırlık

Telefonda çalışan, çevrimdışı açılabilen ders bazlı test uygulaması (PWA). GitHub Pages üzerinden yayınlanır.

## Özellikler
- Ders seçimi, ünite testleri (20 soru) ve tüm ünitelerden dengeli 20 soruluk karma deneme
- Şıklar her seferinde karışık sırayla gelir; her sorudan sonra açıklama gösterilir
- Yanlış yapılan sorular telefonda saklanır, "Yanlışlarım" modunda doğru cevaplanınca listeden düşer
- Ünite bazlı ezber kartları
- İnternet varken her açılışta en güncel soruları çeker, yoksa son indirilen sürümle açılır

## Yeni ders eklemek
1. `data/<ders-kodu>.json` dosyasını `data/itp.json` ile aynı yapıda oluştur.
2. `data/dersler.json` içindeki `dersler` listesine ekle ve `surum` tarihini güncelle.

Soru biçimi: `{"id":"u1-01","u":1,"s":"Soru metni","c":["Doğru","Yanlış","Yanlış","Yanlış","Yanlış"],"d":0,"a":"Açıklama"}`
`d`, doğru şıkkın `c` içindeki sırasıdır; uygulama şıkları zaten karıştırır.
Kod içeren sorularda kod satırları `\n` ile ayrılır, son satır soru cümlesidir.
