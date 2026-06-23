# MILESTONES — KURGU İlerleme Takibi (Prototip)

> **Her oturum başında bu dosyayı oku.** Sıradaki `[ ]` task'ı bul.
> **Tamamlanan task:** `[x]` + tarih ile işaretle.
> **📖 Okunması Gereken** blokları, ilgili PRD/ADR bölümlerini işaret eder — yalnızca o an gerekeni aç (token disiplini).

---

## M0: Proje Altyapısı (AI İşletim Sistemi)
- [ ] Klasör yapısı + yönlendirme dokümanları (CLAUDE.md / AGENTS.md / GUVENLIK.md)
- [ ] HANDOFF.md, MILESTONES.md, CHANGELOG.md, ARCHITECTURE.md, GLOSSARY.md
- [ ] Güvenlik agentı altyapısı (.security-agent.yml, workflow, slash command)
- [ ] Katman CLAUDE.md'leri (core / engine / features / services / ui)
- [ ] Modül spec card'ları (timeline, media-import, ...)

---

## M1: Core Domain Modeli
> 📖 Okunması Gereken: PRD §2 (Veri Modeli), ADR-003 (Timeline), ADR-004 (Proje Dosyası)
- [ ] `core/Project` veri modeli
- [ ] `core/Timeline` — track/clip yapısı
- [ ] `core/TimeCode` — frame ↔ zaman dönüşümü
- [ ] `core/Command` — undo-redo geçmişi
- [ ] Unit testler (kesme/trim/ripple matematiği)

---

## M2: Medya İçe Aktarma + Engine Köprüsü
> 📖 Okunması Gereken: PRD §3 (Medya), ADR-002 (Medya Motoru), GUVENLIK.md §2.1 (güvenlik agentı denetler)
- [ ] `engine/probe_media` (izole süreç)
- [ ] `engine/make_proxy`
- [ ] `features/media-import` — importMedia, generateProxy, readMetadata
- [ ] Unit testler (metadata parse)

---

## M3: Playback (Önizleme)
> 📖 Okunması Gereken: PRD §4 (Oynatıcı)
- [ ] `engine/render_frame`
- [ ] `features/playback` — play, pause, seek, stepFrame (frame-accurate)
- [ ] J-K-L kısayolları (UI bağlandığında)

---

## M4: Timeline Düzenleme
- [ ] `features/timeline` — splitClip, trim, ripple, moveClip, snap
- [ ] Undo-redo entegrasyonu
- [ ] Unit testler

---

## M5: Efektler + Ses
- [ ] `features/effects` — efekt zinciri, GPU shader pass
- [ ] `features/audio` — mixdown, gain, ducking

---

## M6: Export
- [ ] `features/export` — queueExport, getProgress, cancelExport
- [ ] Format presetleri (1080p H.264, 4K, vb.)
- [ ] `engine/encode` kuyruğu

---

## M7: Proje Kaydet/Yükle
- [ ] `features/project` — saveProject, loadProject, autosave (`.kurgu`)
- [ ] Sürüm/uyumluluk kontrolü

---

## M8: Servisler (account / plugins / update)
> 📖 GUVENLIK.md §2.2–2.4 (güvenlik agentı denetler)
- [ ] `services/account` — giriş + lisans seviyesi
- [ ] `services/plugins` — sandbox'lı eklenti host
- [ ] `services/update` — imzalı otomatik güncelleme

---

## M9: UI (React Ekranları)
- [ ] Ana editör layout (timeline + önizleme + medya havuzu)
- [ ] Timeline bileşeni (sürükle-bırak, scrub)
- [ ] Efekt paneli, export diyaloğu, ayarlar

---

## M10: Test + Paketleme + Beta
- [ ] Modüller arası entegrasyon testleri
- [ ] Code signing + imzalı güncelleme kanalı
- [ ] Windows/macOS/Linux build
- [ ] KVKK/GDPR rıza akışı + gizlilik metni
- [ ] Crash report (PII'siz)

---

_Son güncelleme: (iskelet aşaması)_
