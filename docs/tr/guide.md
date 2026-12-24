# Color Picker: Photo & RAL nasıl kullanılır?

Geliştirici tarafından yönetilir (lapnito.cz s.r.o.). Mağazalarla 2026-11-27 tarihinde doğrulandı.

## Başlamadan önce neye ihtiyacım var?

Kameralı bir telefona ve App Store'dan ya da Google Play'den yüklenmiş Color Picker: Photo & RAL'a ihtiyacınız var (bkz. [mevcudiyet](availability.md)). İnternet bağlantısı gerekmez. Mağaza sayfası uygulamayı tamamen çevrimdışı olarak tanımlar. Kameradan veya galeriden renk seçmek için uygulamanın kamera ve fotoğraf erişimine ihtiyacı vardır.

## Kamerayla bir rengi nasıl okurum?

1. Color Picker: Photo & RAL'da kamera yakalamayı açın.
2. Kamerayı duvara, kumaşa veya nesneye tutun.
3. İstediğiniz alan görüntüdeyken kareyi dondurun.
4. Rengi kilitleyin.
5. Güven göstergesini kontrol edin. Işık zorluysa beyaz dengesini kalibre edip yeniden okuyun.

Depodaki README pratik bir not ekler: iyi ve nötr bir ışık kullanın, telefonu sabit tutun.

## Fotoğraftan nasıl renk seçerim?

1. Bir görsel seçin.
2. Uygulamanın baskın tonları çıkarmasına izin verin ya da örnek noktalarını elle yerleştirin.
3. Tam bir noktaya ihtiyacınız olduğunda iki parmakla yakınlaştırın.

## Renk kodunu nasıl alırım?

Kaydedilen rengi açın. Color Picker: Photo & RAL onu HEX, RGB, HSL, CMYK, LAB ve OKLCH olarak gösterir.

## Bir boya rengini nasıl eşleştiririm?

1. Rengi duvardan veya bir fotoğraftan yakalayın.
2. Yerleşik RAL Classic kataloğuyla karşılaştırın. Karşılaştırma Delta E (CIEDE2000) kullanır.
3. Boya markanız başka bir katalog kullanıyorsa o kataloğu içe aktarın ve onunla karşılaştırın.

## Bir paletin erişilebilirliğini nasıl kontrol ederim?

1. Renkleri bir palete koyun ve onlara roller verin.
2. WCAG AA/AAA kontrast kontrolünü çalıştırın.
3. Paleti renk körlüğü simülasyonunda önizleyin (protanopi, döteranopi, tritanopi, gri tonlama).
4. Yinelenen renkler, düşük kontrast ve renk görme riskleri için palet sağlık raporunu okuyun.

## Renkleri projeme nasıl aktarırım?

Paleti seçin ve aracınızın okuduğu formatta dışa aktarın: CSS, SCSS, Tailwind, Design Tokens JSON, SVG, PDF, GIMP GPL, Adobe ASE veya ACO, Apple CLR ya da CSV.

## Kitaplığımı nasıl güvende tutarım?

Cihazda şifreli bir yedek oluşturun. Geri yüklemeden önce geri yükleme önizlemesini kullanın. Google Drive senkronizasyonu isteğe bağlıdır.

## Uygulama olmadan renk kodunu nasıl öğrenirim?

Renk zaten bilgisayardaki dijital bir görseldeyse, masaüstü tasarım yazılımındaki damlalık aracı kodunu okur. README, Color Picker: Photo & RAL'ı gerçek yüzeyler için aynı türden bir araç olarak tanımlar.
