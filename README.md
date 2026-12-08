# QR → Çam Ağacı

Dokununca çam ağacına dönüşen interaktif QR kod sayfası (Navy Night Creative).

- QR koda dokun: zemin yere yatar, modüller kalkıp ışıklı bir ağaç kurar.
- Ağaca dokun: ağaç aynı yoldan QR koda geri döner.
- QR şu an `https://navynightcreative.com` adresine gider.

## Ayarlar

`index.html` içindeki `CONFIG` bloğundan değişir: `url` (QR'ın gideceği link), `hintQR` / `hintTree` (üstteki yazılar), `duration` (geçiş süresi, sn), `particles` (ağaçtaki karakter sayısı). Renkler aynı dosyada `INK`, `GLOW`, `GREENS`, `ORN` listelerindedir.

## Yayınlama

Statik sayfadır, derleme gerekmez. GitHub Pages için: Settings → Pages → Branch: `main`, klasör: `/ (root)`.

QR üretimi için [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT) kullanılır.
