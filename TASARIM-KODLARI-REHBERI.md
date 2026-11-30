# Quiet Luxury Literary — Tasarım Kodları Paketi

Bu paket, **Ortak-Hikaye** projesindeki *Quiet Luxury Literary* tasarım katmanına ait güncellenmiş dosyaları içerir:

1. `index.html` — *Cormorant Garamond*, *Crimson Pro*, *Plus Jakarta Sans* ve *JetBrains Mono* font bağlantıları, başlangıç tema senkronizasyonu (`data-theme` / `dark`) ve dinamik `theme-color` meta etiketi.
2. `src/styles/tokens.css` — *Gündüz Kâğıdı* (`#FAFAEF`) ve *Gece Mürekkebi* (`#12121A`) renk tokenları, tipografi değişkenleri, gölgeler ve geriye dönük uyumluluk alias'ları.
3. `src/styles/editorial-theme.css` — Üst navigasyon cam efekti (`.topbar`), başlık ve okuma tipografisi, bölüm başı terakota *drop cap*, 3D eğimli kitap kapağı (`.home-book-cover`), 3D sayfa çevirme derinliği (`.reader-spread` / `.page-flip-overlay`), gelişmiş **Yazar Profili** kartları/istatistikleri/eser vitrini, **Yazarları Keşfet** filtreleri ve bildirim/alt bilgi stilleri.
4. `src/features/book/App.jsx` — Tema state'i (`ortak_roman_theme`) ve `theme-color` güncellemesi, profil/keşfet yenileme düzeltmeleri, geliştirilmiş yazar profili görünümü, keşfet filtre sekmeleri, okuyucu eser seçici ve erişilebilirlik iyileştirmeleri.
