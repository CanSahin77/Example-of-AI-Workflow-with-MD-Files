# AGENTS.md — KURGU

### Agent Rol Yönlendirmesi
- **Siber Güvenlik Agentı** → `GUVENLIK.md`'ye git. Bu dosyadaki kod yazma protokolünü uygulaman gerekmez; burası kod yazan agentlar içindir.
- **Kod Agentları (Codex)** → Bu dosyadaki protokolü uygula, `GUVENLIK.md`'yi okuma (token disiplini — bkz. "Güvenlik Agentı Sınırı").

> Bu dosya `CLAUDE.md`'nin **Codex** karşılığıdır. İçerik aynı sözleşmeyi tanımlar; runtime farkı dışında protokol aynıdır.

---

## Proje Tek Cümle
**KURGU** — Tauri (Rust çekirdek) + React/TypeScript arayüz + FFmpeg medya motoru ile yapılan çapraz platform (Windows/macOS/Linux) masaüstü video düzenleme uygulaması.

## Çalışma Kuralları (İhlal Etme)
1. Türkçe konuş; semboller İngilizce.
2. Plan iste, sonra kodla.
3. Açıklayarak kodla.
4. Bilinmeyen terim → `GLOSSARY.md`.
5. Adım adım: bitir → test → commit → sıradaki.
6. Küçük commit: `feat(modül): kısa açıklama`
7. Test yazmadan task bitmez (`core/` + `features/` için zorunlu).

## Codex Oturum Protokolü

### Oturum BAŞINDA
1. Bu dosyayı oku (AGENTS.md)
2. `HANDOFF.md` oku — mevcut imzalar (TEKRAR YAZMA, IMPORT ET)
3. `MILESTONES.md` oku — sıradaki `[ ]` task
4. Çalışacağın klasörün `AGENTS.md` / `CLAUDE.md`'sini oku
5. Gerekiyorsa `ARCHITECTURE.md`

### Oturum SONUNDA
1. `HANDOFF.md`'ye yeni imzaları ekle
2. `CHANGELOG.md`'ye ne yaptığını yaz
3. `MILESTONES.md`'de tamamlananı `[x]` + tarih işaretle
4. Modül spec card'ını güncelle

## Mimari — Tek Bakışta
```
UI (src/ui) → Features (src/features) → Core (src/core)
Engine (src/engine, Rust) ve Services (src/services) interface arkasından çağrılır.
```
**Altın Kural:** Bağımlılık tek yönlü. Core kimseyi bilmez.

## Token Tasarrufu
- `docs/PRD.md` BÜYÜK → sadece "PRD §N oku" denince aç.
- `GUVENLIK.md` ve güvenlik raporlarını AÇMA (bkz. Güvenlik Agentı Sınırı).
- `.claudeignore` aktif — `target/ node_modules/ dist/ .tauri/` ve binary'ler dışlanmış.

## Güvenlik Agentı Sınırı
Geniş güvenlik incelemesi için ayrı `AI-Security-CodeReview-Agent` kullanılır.

Normal Codex agentları, sıradan geliştirme işinde geniş OWASP/secret/KVKK/bağımlılık denetimi yapmaz; `GUVENLIK.md`, `security_report.md`, `.security_findings.json` gibi büyük güvenlik dosyalarını, görev güvenliğe özgü değilse açmaz.

Kod commit/push edildikten sonra `AI Security Agent` workflow'u çalışır. Kullanıcı sonucu isterse, mükerrer tam tarama başlatmak yerine en güncel rapor okunur.

Sadece güvenlik agentı `/security-review` çalıştırır, tarayıcı config/workflow değiştirir ve CRITICAL/HIGH bulguları triyaj eder.
