# ARCHITECTURE — KURGU

> Mimari kararlar ve prensipler. Kod yazmadan önce buraya bakılır — kurallar burada netleşir.
> Yeni mimari karar → `docs/DECISIONS/ADR-XXX-baslik.md` açılır, özeti buraya düşülür.

---

## 4 Temel Prensip

### 1. Separation of Concerns
Her katman kendi işini bilir. Timeline modeli timeline'dan, UI UI'dan, engine encode'dan sorumlu. Birbirlerine sızmazlar.
**Pratik kural:** `TimelineModel` ekran çizmez, dosya yazmaz, FFmpeg çağırmaz — sadece veri/işlem modeli.

### 2. Data-Driven & Preset-Driven
Export formatları, efekt parametreleri, kısayollar koda gömülmez; config/preset olarak tanımlanır.
**Pratik kural:** "1080p H.264" gibi bir export ayarını koda yazma → preset tanımı oku.

### 3. Single Source of Truth
Projenin tek doğrusu `Project` modelidir. UI, oynatıcı, export hepsi oradan okur.
**Pratik kural:** Timeline state'i iki yerde tutma. Undo-redo tek komut geçmişi üzerinden.

### 4. Test-First Mentality
Saf mantık otomatik test edilir. Kesme/trim/ripple matematiği saniyede koşan testlerle doğrulanır.
**Pratik kural:** `core/` ve `features/` saf mantığı için unit test ZORUNLU. UI testi sonraki faza kadar manuel.

---

## Katmanlı Kod Yapısı
```
┌─────────────────────────────────────┐
│ UI Layer (src/ui/)                  │  ← React bileşenleri, kullanıcı etkileşimi
└──────────────┬──────────────────────┘
               ↓ kullanır
┌─────────────────────────────────────┐
│ Features Layer (src/features/)      │  ← timeline, playback, effects, audio, export, project
└──────────────┬──────────────────────┘
               ↓ kullanır
┌─────────────────────────────────────┐
│ Core Layer (src/core/)              │  ← Saf TS domain (Project, Timeline, Clip, Track)
└─────────────────────────────────────┘
        ↑ interface ile çağrılır
┌─────────────────────────────────────┐
│ Engine (src/engine/, Rust+FFmpeg)   │  ← decode / encode / render / GPU
│ Services (src/services/)            │  ← account, plugins, update, telemetry
└─────────────────────────────────────┘
```

### Altın Kural
**Bağımlılık tek yönlü akar.** UI → Features → Core. Asla geri değil. Core kimseyi bilmez.

### Katman Açıklamaları
**`src/core/`** — Saf TS iş mantığı (Project, Timeline, Clip, Track, TimeCode). UI/Godot/FFmpeg bağımlı DEĞİL. En kolay test edilen katman. `import { invoke } from "@tauri-apps/api"` GÖRÜLMEZ.

**`src/features/`** — Editör özellikleri. Core'u kullanır, Engine ve Services'i **interface üzerinden** çağırır. UI'ı bilmez — UI ne göstereceğini feature'dan sorar.

**`src/engine/`** — Rust tarafı (Tauri command). Decode/encode/render/GPU pipeline. JS tarafından sadece tanımlı command yüzeyiyle konuşur. Güvenilmeyen medya burada **izole** işlenir (bkz. GUVENLIK.md §2.1).

**`src/services/`** — Dış servisler (account, plugins, update, telemetry). **Tek interface arkasında**. SDK değişirse yalnızca bu katman değişir. Pattern: `IUpdateService` + `TauriUpdateService`.

**`src/ui/`** — React controller'lar. Görsel mantık; feature'a iletir, sonucu gösterir.

---

## Bağımlılık Tek Yönlülüğünü Kim Garanti Eder
- **Code review:** Yeni dosyada katman ihlali kontrol et.
- **Klasör CLAUDE.md'leri:** Her katmana özel "YAPMA" listesi.
- **Lint kuralı (ileride):** `core/` içinde Tauri/React importu yasaklanır.

---

## ADR — Architecture Decision Records
Her büyük mimari karar için kısa belge → `docs/DECISIONS/`. Özet buraya düşülür.

### ADR Şablonu
```markdown
# ADR XXX: Başlık
Durum: Kabul edildi / Önerildi / Reddedildi / Üzerine yazıldı
Tarih: YYYY-MM-DD
İlgili: ADR-YYY (varsa)

## Bağlam
## Karar
## Gerekçe
## Sonuç
```

## Mevcut ADR'ler (Özet)

### ADR-001: Tauri (Electron Değil)
**Karar:** Tauri + Rust çekirdek + React arayüz.
**Gerekçe:** Daha küçük binary, düşük bellek, yetenek-bazlı güvenlik modeli, native performans. Video gibi ağır iş için Rust köprüsü avantajlı.
**Trade-off:** Rust tarafı ekip için yeni — köprü yüzeyi dar tutulur.
**Detay:** `docs/DECISIONS/ADR-001-tauri-secimi.md`

### ADR-002: Medya Motoru — FFmpeg, İzole Süreçte
**Karar:** Decode/encode için FFmpeg; güvenilmeyen medya **ayrı süreçte (sandbox)** parse edilir.
**Gerekçe:** En çok CVE üreten yüzey medya parse'ı; çökme ana uygulamayı düşürmemeli (bkz. GUVENLIK.md §2.1).
**Detay:** `docs/DECISIONS/ADR-002-medya-motoru.md`

### ADR-003: Timeline Veri Modeli — Immutable + Komut Geçmişi
**Karar:** Timeline state'i immutable; her düzenleme bir komut → undo-redo tek geçmiş üzerinden.
**Gerekçe:** Single Source of Truth + güvenilir undo-redo + test edilebilir saf mantık.
**Detay:** `docs/DECISIONS/ADR-003-timeline-modeli.md`

### ADR-004: Proje Dosyası Formatı — `.kurgu` (JSON konteyner)
**Karar:** Proje dosyası JSON manifest + medya referansları (gömülü medya yok, yol referansı).
**Gerekçe:** Okunabilir, versiyonlanabilir, çakışma çözümü kolay; büyük medya kopyalanmaz.
**Detay:** `docs/DECISIONS/ADR-004-proje-dosyasi.md`

### ADR-005: Eklenti Sandbox — Yetenek Bazlı İzin (Plan)
**Durum:** Önerildi — Faz 4'te netleşecek.
**Karar:** Eklentiler varsayılan izinsiz; dosya/ağ erişimi capability ile açılır, manifest imzalanır.
**Gerekçe:** Üçüncü parti kod en büyük supply-chain riski (bkz. GUVENLIK.md §2.2).

---

## Performans Hedefleri
- **60 FPS arayüz**, timeline scrub'da takılma yok
- **Frame-accurate seek** < 100 ms (proxy ile)
- **Export başlatma** anlık; encode arka planda, ilerleme bildirimi
- **Soğuk açılış** < 2 saniye
- **Binary boyutu** Tauri ile minimal

## Güvenlik Ana Noktaları (Detay GUVENLIK.md'de)
- Güvenilmeyen medya izole süreçte parse edilir
- Eklentiler sandbox + imzalı manifest
- Güncelleme imzalı (code signing), downgrade koruması
- Lisans doğrulaması sunucu teyitli
- Telemetri KVKK/GDPR rıza akışına bağlı
- Signing/API key asla commit edilmez

## Bu Dosyayı Güncelleme
- Yeni mimari karar → `docs/DECISIONS/ADR-XXX-*.md` aç, buraya 3-5 satır özet düş
- ADR üzerine yazılırsa → "Üzerine yazıldı" işaretle, yeni ADR'e link ver
- Prensip değişikliği → CHANGELOG'a "Dikkat" notu, etkilenen modüllere haber
