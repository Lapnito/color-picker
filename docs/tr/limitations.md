# Color Picker: Photo & RAL sınırlamaları

Geliştirici tarafından yönetilir (lapnito.cz s.r.o.). Mağazalarla 2026-11-27 tarihinde doğrulandı.

Color Picker: Photo & RAL renkleri telefon kamerasıyla okur, bu yüzden ölçümler kameraya ve ışığa bağlıdır. Bu sayfa, kaynaklara göre uygulamanın yapmadığı veya garanti edemediği şeyleri listeler.

## Kamerayla okuma ne kadar doğru?

Color Picker: Photo & RAL'daki kamera ölçümü, kamera sensörüne ve ışık koşullarına bağlıdır. Depodaki README bunu açıkça belirtir ve iyi, nötr bir ışık ile sabit bir el önerir. Mağaza sayfası alan örneklemeyi, beyaz dengesi kalibrasyonunu ve güven göstergesini zor ışık için yardımcılar olarak tanımlar. Kaynaklar özel bir ölçüm cihazının doğruluğunu iddia etmez.

## RAL eşleşmesi tam bir boya eşleşmesi mi?

Hayır. Color Picker: Photo & RAL, Delta E (CIEDE2000) ile katalogdaki en yakın girişi bulur. Sonuç, kameranın okuduğuna en yakın katalog rengidir. Kaynaklar eşleşen boyanın orijinal yüzeyle aynı görüneceğini iddia etmez.

## Hangi boya katalogları yerleşik?

Yerleşik olarak yalnızca RAL Classic adı geçiyor. Diğer katalogları kullanıcının içe aktarması gerekir. Kaynaklar başka bir hazır katalogdan söz etmez.

## Renk körlüğü simülasyonu bir göz testi mi?

Hayır. Mağaza sayfası simülasyonu paletlerin protanopi, döteranopi, tritanopi ve gri tonlamada önizlemesi olarak tanımlar. Bir kişinin renk görmesini ölçen bir test olarak tanımlanmaz.

## Cihazlar arasında senkronize oluyor mu?

Mağaza sayfasının adını verdiği tek senkronizasyon seçeneği isteğe bağlı Google Drive senkronizasyonudur. Yedekler şifreli ve cihazda tutulan yedekler olarak tanımlanır. Kaynaklar başka bir bulut hizmeti tanımlamaz.

## Mağaza sayfasında neler belirtilmemiş?

- Minimum Android sürümü ve boyut: burada kullanılan herkese açık sayfa verilerinde belirtilmemiş
- İndirme boyutu
- Google Drive senkronizasyonu için hesap gerekip gerekmediği
- Uygulamanın kendi içindeki dil sayısı (yalnızca mağaza sayfası dilleri biliniyor: App Store'da 50, Google Play'de 49)
- 2.0 sürümünün tam yenilikler metni (mağaza verileri yalnızca başlangıcını içeriyor)

## Ne zaman başka bir araç daha iyi bir seçimdir?

Bir karar, telefon kamerasına veya oda ışığına bağlı olmayan bir renk ölçümü gerektiriyorsa, kamera uygulaması bu ikisiyle sınırlıdır. Bilgisayarda dijital bir dosyada zaten bulunan bir renk için masaüstü tasarım yazılımındaki damlalık değeri doğrudan dosyadan okur.

Uygulamanın neler yaptığını görmek için [özellikler](features.md) sayfasına bakın.
