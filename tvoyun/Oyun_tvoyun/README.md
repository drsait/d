# Oyun
## Kurulum
1. Arşivin içeriğini drsait/d deposunda GitHub Pages için yayımlanan dizinin tvoyun klasörüne koy. index.html, liste.json ve oyunlar klasörü doğrudan tvoyun içinde kalmalı. IPK dosyasını GitHub’a yükleme.
2. https://drsait.github.io/d/tvoyun/ adresinde oyun kartlarını kontrol et.
3. Oyun_1.0.1.ipk dosyasını webOS Dev Manager ile TV'ye kur. Adres hazır. Önceki Oyun uygulamasını kaldırmadan güncelleyebilirsin.
4. Menüde Bağlantı seçeneğiyle veya açılışta bir tuşa basarak adresi değiştirebilirsin. Çevrimdışı oyna kurulumdaki iki oyunu kullanır.
5. Jekyll kapalıysa liste.json işlenmez. Bu durumda menü drsait/d deposunun herkese açık GitHub API dizinini kullanmayı dener. Bu yedek yöntem yalnızca varsayılan daldaki tvoyun/oyunlar klasörünün doğrudan altındaki HTML dosyalarını listeler. Dizin erişilemezse Tetris ve Hafıza kartları ilk açılışta yine görünür.

## Güncelleme
Tetris'i güncellemek için oyunlar/Tetris.html dosyasını aynı adla değiştir. Yeni oyun için oyunlar klasörüne tek başına çalışabilen bir .html dosyası koy. Örneğin oyunlar/Labirent.html. Harici resimler ve betikler de oyunun klasöründe göreli adreslerle kullanılabilir. Alt klasörle çalışırken oyunlar/Labirent/index.html kullanabilirsin. Yardımcı .html dosyaları da listelenir. Dosya adlarında harf, sayı, kısa çizgi veya alt çizgi tercih et. Başına YAML üst bilgisi koyma. GitHub Pages her yayında liste.json dosyasını kendisi oluşturur.
Menü açıkken dakikada bir yayın denetlenir. Her oyun açılışında güncel HTML yeniden istenir. Devam eden oyun kesilmez. GitHub Pages yayın ve önbellek gecikmesi olabilir. Yeni IPK yalnız başlatıcının kendisi için gerekir. LG geliştirici modu ve oturum süresi kuralları geçerlidir.

## Kumanda
Yönlerle kartı seç. OK oyunu açar. 0 ile seçili oyunun kumanda eşlemelerini aç. Tuş ata → kumandadaki kaynak tuş → ekranda hedef tuş → OK. Eşlemeyi silmek için satırı aç ve Kaldır'ı seç. Ayarlar oyun yoluna ve kullanılan web adresine göre cihazda tutulur. Dosyanın adını değiştirmek yeni bir profil açar.
Geri, oyuna göre menüye döner. Tetris'te oyun sırasında Geri mola verir. Molada Oyunlar'ı seç. Başlangıçta Geri oyun listesine döner. Tetris'in kendi 9 tuşuyla açılan ayarları ayrıca kullanılabilir. İki eşleme çakışırsa önce ortak ayar sonra oyun içi ayar çalışır.
Aktarılan tuşlar klavye olaylarıdır. TV'nin uygulamaya iletmediği tuşlar, sistemin Geri tuşu, güvenilir fiziksel giriş gerektiren oyunlar, yalnızca dokunmatik veya oyun kolu bekleyen oyunlar ve bazı dış çerçeveler desteklenmeyebilir. Yeni oyunlar aynı web alanında çalışır. Yalnızca güvendiğin ve paylaşma hakkın olan dosyaları yükle. GitHub Pages sitesine parola veya gizli bilgi koyma.
