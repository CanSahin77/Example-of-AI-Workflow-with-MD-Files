# CLAUDE.md — KURGU

### Agent Rol Yönlendirmesi
- **Siber Güvenlik Agentı** → `GUVENLIK.md`'ye git. Bu dosyadaki kod yazma protokolünü uygulaman gerekmez; burası kod yazan agentlar içindir.
- **Kod Agentları** → Bu dosyadaki protokolü uygula, `GUVENLIK.md`'yi okuma (token disiplini — bkz. "Güvenlik Agentı Sınırı").

> **Her oturumun ilk dosyası burası.** Kısa ve kritik tutuldu. Detaylar başka dosyalarda yönlendirildi.

---

## Proje Tek Cümle
**KURGU** — Tauri (Rust çekirdek) + React/TypeScript arayüz + FFmpeg medya motoru ile yapılan, **çapraz platform (Windows/macOS/Linux) masaüstü video düzenleme uygulaması**. Hedef: hızlı, frame-accurate, eklenti destekli bir kurgu programı.

## Geliştirici Profili
- **Kullanıcı:** Tek kişilik stüdyo, ilk büyük masaüstü uygulaması
- **Kod yetkinliği:** Okur ama yazmaz → Claude yazar, kullanıcı anlar/onaylar
- **İletişim:** Tamamen Türkçe (sınıf/fonksiyon isimleri İngilizce — best practice)
- **Tempo:** Plan-sonra-kod, küçük commit, adım adım

## Çalışma Kuralları (İhlal Etme)
1. **Türkçe konuş.** Açıklamalar ve yorum satırları Türkçe; semboller İngilizce.
2. **Plan iste, sonra kodla.** Büyük işe başlamadan kısa plan çıkar, onay al.
3. **Açıklayarak kodla.** Sadece kod atma — ne yaptığını anlat.
4. **Terimleri basitleştir.** Bilinmeyen terim çıkarsa `GLOSSARY.md`'ye bak veya ekle.
5. **Adım adım.** Bir özelliği bitir, test et, commit et, sonra sıradakine geç.
6. **Küçük commit.** Format: `feat(modül): kısa açıklama`
7. **Test yazmadan task bitmez.** `core/` ve `features/` saf mantığı için unit test ZORUNLU (UI testi sonraki faza kadar manuel).

## Claude Oturum Protokolü

### Oturum BAŞINDA
1. **Bu dosyayı oku** (CLAUDE.md)
2. **`HANDOFF.md`** oku — mevcut sınıf/fonksiyon rehberi (TEKRAR YAZMA, IMPORT ET)
3. **`MILESTONES.md`** oku — sıradaki `[ ]` task'ı bul
4. **Çalışacağın klasörün `CLAUDE.md`'sini oku** (örn. `src/features/timeline/CLAUDE.md`)
5. Gerekiyorsa **`ARCHITECTURE.md`**'ye bak (mimari kural hatırlatma)

### Oturum SONUNDA
1. **`HANDOFF.md`'ye** yazdığın yeni sınıf/method'ları ekle (tablo formatı)
2. **`CHANGELOG.md`'ye** o oturumda ne yaptığını yaz
3. **`MILESTONES.md`'de** tamamlanan task'ları `[x]` + tarih ile işaretle
4. **Modül CLAUDE.md'sini** güncelle (yeni kural veya YAPMA çıktıysa)

### Altın Kurallar
- **1 oturum = 1 modül = 1 görev**
- **`core/` fonksiyonu varsa tekrar yazma — import et**
- **Her fonksiyon tek iş yapsın**
- **Config/preset kullan, sabit değer gömme**
- **HANDOFF.md güncellenmeden oturum kapanmaz**

## Token Tasarrufu Kuralları
- **`docs/PRD.md` BÜYÜK** → Her oturumda OKUMA. Sadece "PRD §N oku" denince aç (bölüm referansları `MILESTONES.md`'deki "📖 Okunması Gereken" bloklarında).
- **`docs/DESIGN_RATIONALE.md`** → Bir konu tekrar gündeme gelirse buraya bak (reddedilmiş mi diye).
- **`GUVENLIK.md` ve güvenlik raporlarını AÇMA** — bkz. "Güvenlik Agentı Sınırı".
- **`.claudeignore` aktif** — `target/`, `node_modules/`, `dist/`, `.tauri/`, medya/binary'ler dışlanmış. Bunları görmeye çalışma.
- **Spesifik dosya iste** — "timeline'a bak" yerine direkt `src/features/timeline/TimelineModel.ts` aç.

## Mimari — Tek Bakışta
```
UI Layer (src/ui/)                 ← React bileşenleri, kullanıcı etkileşimi
   ↓
Features Layer (src/features/)      ← Editör özellikleri (timeline, effects, export...)
   ↓
Core Layer (src/core/)             ← Saf TS domain (proje/timeline modeli) — hiçbir şeye bağımlı değil
   ↑
Engine Layer (src/engine/)         ← Rust köprüsü: decode/encode/render/GPU (FFmpeg)
Services Layer (src/services/)     ← Dış servisler (account, plugins, update, telemetry)
```
**Altın Kural:** Bağımlılık tek yönlü. UI → features → core. Asla geri değil. Core kimseyi bilmez. Engine ve Services interface arkasında çağrılır.

## Klasör Haritası
```
KURGU/
├── CLAUDE.md             ← BURADASIN (kod agentı girişi + rol ayrımı)
├── AGENTS.md             ← Aynı protokolün Codex karşılığı
├── GUVENLIK.md           ← Siber güvenlik agentının alanı (kod agentı AÇMAZ)
├── HANDOFF.md            ← Fonksiyon/sınıf rehberi (önce buraya bak)
├── MILESTONES.md         ← Sıradaki task + 📖 okuma referansları
├── CHANGELOG.md          ← Değişiklik günlüğü
├── ARCHITECTURE.md       ← Mimari kararlar + ADR özetleri
├── GLOSSARY.md           ← Terim sözlüğü
├── README.md             ← Repo dışından bakış
├── SECURITY_AGENT_USAGE.md ← Güvenlik agentı nasıl çalıştırılır
├── .claudeignore         ← Token tasarrufu — bu dosyaları okuma
├── .security-agent.yml   ← Güvenlik tarayıcı config (güvenlik agentının)
├── .securityignore       ← Tarama dışı yollar
├── .claude/
│   ├── settings.local.json
│   └── commands/security-review.md   ← /security-review slash command
├── .github/workflows/ai-security-agent.yml  ← Push sonrası otomatik tarama
├── docs/
│   ├── PRD.md            ← Tam ürün gereksinimi (SADECE istendiğinde oku)
│   ├── DESIGN_RATIONALE.md
│   └── DECISIONS/        ← ADR'ler
└── src/
    ├── core/             ← Saf domain (Timeline, Clip, Track, Project)
    ├── engine/           ← Rust köprüsü (decode/encode/render — FFmpeg)
    ├── features/         ← Özellik modülleri (her birinin CLAUDE.md'si var)
    ├── services/         ← Dış servisler (account, plugins, update, telemetry)
    └── ui/               ← React UI controller'lar
```

## Modül / Sistem Özetleri (Detay PRD'de)

| Modül | Tek Cümle |
|-------|-----------|
| **timeline** | Zaman çizelgesi modeli: track, clip, kesme/ripple/trim, snap, undo-redo |
| **media-import** | Medya içe aktarma, thumbnail + proxy üretimi, metadata okuma |
| **playback** | Frame-accurate önizleme, seek, oynat/duraklat, J-K-L |
| **effects** | Efekt/geçiş/filtre zinciri, GPU shader pipeline |
| **audio** | Ses miksaj, dalga formu, ducking, seviye otomasyonu |
| **export** | Render/encode kuyruğu, format presetleri, ilerleme |
| **project** | `.kurgu` proje dosyası kaydet/yükle, autosave, sürüm |
| **account** | Giriş, abonelik/lisans doğrulama (services) |
| **plugins** | Üçüncü parti eklenti yükleme + **sandbox** (services) |
| **update** | İmzalı otomatik güncelleme (services) |

## Modüller Arası Bağlantılar
```
media-import  → timeline      (klip oluşturma için medya referansı)
timeline      → playback      (oynatıcı timeline state'inden render ister)
timeline      → engine        (frame render / encode çağrısı)
effects       → engine        (GPU shader pass)
audio         → engine        (ses mixdown)
export        → timeline+engine(timeline'ı encode kuyruğuna verir)
project       → tüm features  (state serileştirme: kaydet/yükle)
plugins       → features      (sandbox arkasından sınırlı API)
account       → export/cloud  (lisans seviyesi özellik kapısı)
```

## Güvenlik Ana Noktaları (Hatırlatma — Detay GUVENLIK.md'de)
- **Güvenilmeyen medya parse etme** en büyük saldırı yüzeyi → decode izole süreçte, sandbox.
- **Eklentiler sandbox'ta** çalışır — dosya sistemi/ağ erişimi yetenek (capability) bazlı.
- **Otomatik güncelleme imzalıdır** (code signing) — imzasız paket kurulmaz.
- **Lisans/abonelik doğrulaması** istemciye körü körüne güvenmez.
- **Telemetri KVKK/GDPR rıza akışına** bağlıdır — opt-out saygı görür.
- **Signing key / API key ASLA commit edilmez** → `.env` + `.gitignore`.

## Güvenlik Agentı Sınırı

Bu proje geniş güvenlik incelemesi için ayrı bir **`AI-Security-CodeReview-Agent`** kullanır.

### Kod Agentları İçin Kural
- Normal özellik/refactor/changelog/dokümantasyon/bug-fix işinde geniş OWASP denetimi, secret taraması, KVKK/gizlilik denetimi, bağımlılık güvenlik denetimi **YAPMA**.
- `GUVENLIK.md`, `security_report.md`, `.security_findings.json` gibi büyük güvenlik dosyalarını, kullanıcı açıkça istemedikçe **AÇMA**.
- Commit/push sonrası `AI Security Agent` GitHub Actions workflow'unun otomatik çalışmasına bırak.
- Kullanıcı güvenlik sonucu sorarsa, yeni baştan tarama başlatma — en güncel güvenlik raporunu oku.

### Güvenlik Agentının Görevleri (kod agentı yapmaz)
- Açıkça istendiğinde `/security-review` veya güvenlik tarayıcısını çalıştırır.
- OWASP, secret, medya parse, eklenti sandbox, güncelleme imzası, bağımlılık ve kod desenlerini tarar.
- CRITICAL/HIGH bulguları gerçek pozitif kabul etmeden önce triyaj eder.
- Sadece kullanıcı isteyince düzeltme rehberi üretir ve güvenlik config/workflow dosyalarını günceller.

### Token Disiplini
Güvenlik analizi merkezileştirilmiştir; mükerrer token harcamasını önler. Normal Claude/Codex agentları istenen işe + normal testlere odaklanır. Güvenlik/KVKK incelemesi açıkça istenmedikçe güvenlik agentı workflow'una aittir.

## Bu Dosyayı Güncelleme
- Yeni kalıcı kural → buraya kısa not düş
- Yeni modül kategorisi → "Klasör Haritası" güncelle
- Detay değişikliği → ilgili modül CLAUDE.md'sine yaz, buraya YAZMA
