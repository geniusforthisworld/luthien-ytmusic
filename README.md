# YouTube Music for Desktop · Luthien 1.9.07

**Windows x64 için bağımsız masaüstü uyarlaması.** Bu dağıtım, [Venipa'nın ytmdesktop2 projesi](https://github.com/Venipa/ytmdesktop2) üzerine kuruludur. Google veya YouTube tarafından yayımlanmaz. Arşivde ses kaydı veya Luthien sunucu kodu bulunmaz.

## Kurulum

1. [Sürümlerden](https://github.com/geniusforthisworld/luthien-ytmusic/releases/latest) Windows kurulumunu indir. Kurulum dijital imzasızdır. Dosyanın SHA-256 özetini kontrol et. Daha önce YouTube Music for Desktop kurduysan aynı uygulama kimliği nedeniyle mevcut kurulumun güncellenebilir.
2. Uygulama açıkken Windows bildirim alanında oynatıcı simgesine sağ tıkla. **Luthien Yayın Kartları** seçeneğini aç.
3. [Luthien panelinde](https://luthien.com.tr/panel) **Kick Bot Ayarları → Widget galerisi → YouTube Music** yolundan kartını kaydet. **Windows kodu al**'a bas. Kodu yardımcıya yapıştır, **Bağlan** ve ardından **Yayında göster**'i seç.
4. Kartın özel bağlantısını OBS'ye tarayıcı kaynağı olarak ekle. Sesi OBS'de ayrıca ayarla. [Kurulum ve tasarım örnekleri](https://luthien.com.tr/muzik#youtube)

Yardımcı açıkken parça ve sanatçı adı, süre ve oynatma konumu bilgisayarda önizlenir. Luthien'e gönderim için eşleştirme ve paylaşım onayı gerekir. Tepsi menüsündeki bu bağlantı parça kapaklarını aktarmaz. Windows medya oturumunu kullanan bağımsız yardımcıda isteğe bağlı kapak desteği bulunur. Yayından sonra **Kartı gizle**'yi seç. Tepsi menüsünden parça ve sanatçı adını, istersen süreyle birlikte kopyalayabilirsin.

## Kaynak ve derleme

Sürüm ekindeki **Luthien-YouTube-Music-1.9.07-Source.zip** dosyasında oynatıcı kaynakları, Windows kart yardımcısı, derleme betikleri, bağımlılık listesi ve lisans bildirimleri yer alır. GitHub'ın otomatik oluşturduğu depo arşivleri yalnızca bu açıklama gibi depo dosyalarını içerir.

Windows x64, Node 24, pnpm 11, Windows SDK ve .NET Framework 4.8 kullanılır. Kaynak arşivindeki BUILD.md adımlarını izle. Yalnızca küçük yayın kartı yardımcısı gerekiyorsa [Luthien'in indirme sayfası](https://luthien.com.tr/muzik) yeterlidir.

## Kaynaklar

- [YouTube Music for Desktop / Venipa](https://github.com/Venipa/ytmdesktop2) · Özgün projenin kök LICENSE metni ve kaynak bildirimleri arşive dahil edildi.
- [Electron](https://github.com/electron/electron) · Çalışma ortamı ve Chromium bildirimleri kurulum paketinde yer alır.
- [Luthien](https://luthien.com.tr) · Yayın kartı, Windows yardımcısı ve tepsi menüsü bağlantısı.
