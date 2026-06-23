# PRD — KURGU Ürün Gereksinim Dokümanı

> **BÜYÜK DOSYA — her oturumda OKUMA.** Sadece `MILESTONES.md`'deki "📖 PRD §N oku" işareti seni buraya yönlendirince ilgili bölümü aç.
> Bölüm numaraları sabittir; agent yalnızca ihtiyaç duyduğu §'i okur (token disiplini).

---

## §1 Vizyon
KURGU; hızlı, frame-accurate, eklenti destekli ve çapraz platform bir masaüstü video kurgu uygulamasıdır. Hedef kitle: içerik üreticiler ve küçük stüdyolar. Fark: hafif (Tauri), güvenli (sandbox'lı medya/eklenti) ve şeffaf (yerel öncelikli, rıza-bağlı telemetri).

## §2 Veri Modeli
- **Project**: tek doğruluk kaynağı. timeline + medya referans listesi + proje ayarları (fps, çözünürlük).
- **Timeline**: track listesi. Her track sıralı clip listesi tutar.
- **Clip**: bir medya kaynağının `[in, out]` aralığı + track üzerindeki konumu.
- **TimeCode**: frame ↔ saniye dönüşümü (fps duyarlı). Tek dönüşüm noktası.
- **Command**: her düzenleme bir komut; `CommandHistory` undo-redo'yu yönetir.
> İlgili: ADR-003 (immutable timeline), ADR-004 (`.kurgu` dosya formatı).

## §3 Medya
- İçe aktarma: kullanıcı dosya seçer → metadata okunur (süre, fps, çözünürlük, codec).
- **Proxy**: 4K gibi ağır medyada düzenleme hızı için düşük çözünürlüklü kopya üretilir.
- Thumbnail: timeline ve medya havuzu için.
- **Güvenlik:** Güvenilmeyen medya **izole süreçte** parse edilir (bkz. GUVENLIK.md §2.1 — güvenlik agentı denetler). ADR-002.

## §4 Oynatıcı (Playback)
- Frame-accurate seek, oynat/duraklat, kare kare ilerleme.
- J-K-L gezinme (geri/dur/ileri, hız kademeli).
- Önizleme engine'den render edilen frame'i gösterir; proxy varsa proxy'den.

## §5 Timeline Düzenleme
- Kesme (split), trim, ripple, klip taşıma, snap.
- Çoklu track, üst track alt track'i örter.
- Undo-redo tüm düzenlemeleri kapsar.

## §6 Efektler & Geçişler
- Klip başına efekt zinciri (sıralı uygulanır).
- GPU shader pass; parametreler preset/keyframe ile.
- Geçişler iki klip arası (cross-dissolve vb.).

## §7 Ses
- Çoklu ses track'i, seviye otomasyonu, dalga formu görünümü.
- Ducking (konuşma gelince müzik kısılır).

## §8 Export
- Format presetleri (1080p H.264, 4K H.265, sosyal medya dikey vb.).
- Arka plan encode kuyruğu + ilerleme + iptal.
- Premium presetler lisans seviyesine bağlı (account servisi; istemciye körü körüne güvenilmez — GUVENLIK.md §2.4).

## §9 Proje Dosyası
- `.kurgu` = JSON manifest + medya **yol referansları** (gömülü medya yok).
- Autosave + sürüm alanı + geriye dönük uyumluluk kontrolü. ADR-004.

## §10 Eklentiler
- Üçüncü parti efekt/araç eklentileri.
- **Sandbox + capability bazlı izin + imzalı manifest** (GUVENLIK.md §2.2). ADR-005.

## §11 Güncelleme & Dağıtım
- İmzalı otomatik güncelleme (code signing), downgrade koruması (GUVENLIK.md §2.3).
- Windows/macOS/Linux paketleri.

## §12 Gizlilik & Telemetri
- Telemetri varsayılan KAPALI; açık rıza akışıyla açılır, opt-out saygı görür.
- Yalnızca anonim kullanım metriği; proje içeriği/PII gönderilmez (GUVENLIK.md §2.6).
