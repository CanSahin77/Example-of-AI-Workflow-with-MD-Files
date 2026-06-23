# KURGU — Video Düzenleme Uygulaması

> Çapraz platform (Windows / macOS / Linux) masaüstü **video kurgu** uygulaması. Frame-accurate timeline, GPU hızlandırmalı efektler, eklenti desteği ve imzalı otomatik güncelleme.

**Stack:** Tauri (Rust çekirdek) + React / TypeScript arayüz + FFmpeg medya motoru.

## Bu repo iki agent tarafından geliştirilir

KURGU'nun asıl iskeleti koddan önce **markdown yönlendirme katmanıdır** — yani agentların hangi dosyayı, hangi sırayla okuyup neyi okumayacağını tanımlayan bir "AI işletim sistemi".

| Agent | Giriş dosyası | Sorumluluk |
|-------|---------------|------------|
| **Kod Agentı** (Claude / Codex) | `CLAUDE.md` / `AGENTS.md` | Özellik, refactor, test, dokümantasyon |
| **Siber Güvenlik Agentı** | `GUVENLIK.md` | Tehdit modeli, OWASP/secret taraması, sandbox & imza denetimi, bulgu triyajı |

Her okuyucu (insan veya agent) **önce kök `CLAUDE.md`'yi** açar; rol ayrımı o dosyanın ilk satırlarındadır.

## Yön levhası
- `CLAUDE.md` / `AGENTS.md` — Kod agentı protokolü + rol yönlendirmesi
- `GUVENLIK.md` — Siber güvenlik agentının alanı (kod agentı açmaz)
- `ARCHITECTURE.md` — Katmanlı mimari + ADR özetleri
- `HANDOFF.md` — Global fonksiyon/imza rehberi
- `MILESTONES.md` — İlerleme + okuma referansları
- `CHANGELOG.md` — Değişiklik günlüğü
- `GLOSSARY.md` — Terim sözlüğü
- `docs/PRD.md` — Tam ürün gereksinim dokümanı

## Katmanlı yapı
```
UI → Features → Core        (tek yönlü bağımlılık)
Engine (Rust/FFmpeg) ve Services interface arkasından çağrılır
```

## Durum
**Prototip — proje iskeleti kuruluyor.** Bu repoda şu an yalnızca yönlendirme dokümanları + klasör iskeleti vardır.
