# DESIGN RATIONALE — KURGU

> Bir konu tekrar gündeme gelirse önce buraya bak: daha önce tartışıldı mı, reddedildi mi?
> Reddedilen fikirleri burada tutmak, aynı tartışmayı tekrar açmayı önler (token + zaman tasarrufu).

---

## Reddedilen / Ertelenen Kararlar

### ❌ Electron (Reddedildi)
Daha büyük binary ve yüksek bellek. Tauri seçildi (ADR-001). Tekrar açma.

### ❌ Gömülü medya (proje dosyasına video gömme) (Reddedildi)
`.kurgu` dosyası şişerdi, sürümleme/çakışma çözümü zorlaşırdı. Yol referansı seçildi (ADR-004).

### ❌ Web tabanlı / bulut-öncelikli editör (Ertelendi)
MVP yerel-öncelikli masaüstü. Bulut senkron sonraki faz; şimdilik kapsam dışı.

### ❌ Kendi codec'imizi yazmak (Reddedildi)
FFmpeg olgun ve test edilmiş. Kendi demuxer'ımız hem gereksiz hem güvenlik riski. (Bkz. GUVENLIK.md §2.1 — parse yüzeyi zaten en riskli alan.)

### ⏸️ Bulut render farm (Ertelendi)
Lansman sonrası değerlendirilecek. MVP'de export yerel.

### ⏸️ AI tabanlı otomatik kurgu / altyazı (Ertelendi)
İlgi çekici ama MVP odağını dağıtır. Eklenti API'si olgunlaşınca eklenti olarak gelebilir.

---

## Kalıcı Tasarım İlkeleri (Tartışmaya Kapalı)
- **Yerel öncelikli.** Kullanıcı verisi varsayılan olarak cihazda kalır.
- **Tek doğruluk kaynağı:** `Project`. State çoğaltma yok.
- **Güvenlik koddan değil mimariden gelir:** izolasyon + sandbox + imza, sonradan eklenen yama değil.
