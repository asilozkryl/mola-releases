# Mola sürüm paketleri

Mola'nın masaüstü uygulaması ve sunucusu için kurulum paketleri burada yayımlanır.
Kaynak kod bu depoda değildir.

**İndirmek için:** [en son sürüm](https://github.com/asilozkryl/mola-releases/releases/latest)

| Dosya | Kimler için |
|---|---|
| `Mola_X.Y.Z_x64-setup.exe`, `.msi` | Windows 10/11 (64 bit) |
| `Mola_X.Y.Z_aarch64.dmg` | macOS 11+ (Apple Silicon) |
| `Mola_X.Y.Z_amd64.deb` | Debian / Ubuntu 22.04+ |
| `Mola-X.Y.Z-1.x86_64.rpm` | Fedora / openSUSE |
| `Mola_X.Y.Z_amd64.AppImage` | Kurulum gerektirmeyen tek dosya (Linux) |
| `mola-server-X.Y.Z-*` | Sunucu ve web arayüzü: Linux, Windows, macOS |

macOS paketi 1.12.1'den beri Apple'ın Developer ID sertifikasıyla imzalı ve noter onaylıdır; ilk
açılışta ek bir adım gerekmez. 1.12.0 ve öncesinin macOS paketleri sertifikasızdır: ilk açılışta
uygulamaya sağ tıklayıp "Aç" demek gerekir. Windows paketleri imzasızdır: SmartScreen "bilinmeyen
yayıncı" uyarısı verir ("Ek bilgi" → "Yine de çalıştır"). Dosya sağlamaları her sürümdeki
`SHA256SUMS.txt` içindedir.

Mac'te 1.12.0 ya da öncesinden 1.12.1'e geçerken anahtarlık "Mola WebCrypto Master Key" için bir kez
daha parola sorar; "Her Zaman İzin Ver" de. Sonraki güncellemelerde sorulmaması gerekir; parola kabul
edilmiyorsa çaresi 1.12.1 sürüm notundadır.

Masaüstü uygulaması yeni sürüm olup olmadığına bu depodan bakar. 1.5.0'dan itibaren kendini de buradan
günceller: yeni sürüm çıkınca köşedeki nottan "Güncelle ve yeniden başlat" demek yeterlidir. 1.4.2 ve
öncesini kullananlar 1.5.0'ı (ya da sonrasını) bir kez elle kurmalıdır.

Sürümlerdeki `.sig` dosyaları ve `latest.json` uygulamanın kendini güncellemesi içindir: `.sig`
paketin imzası, `latest.json` güncelleme bildirimidir. Elle indirmen gerekmez.
