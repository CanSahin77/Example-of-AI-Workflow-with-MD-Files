# HANDOFF — KURGU Global Fonksiyon/Sınıf Rehberi

_Son güncelleme: (iskelet aşaması — henüz kod yok)_

> **Her oturumda ilk bu dosyayı oku.** Mevcut sınıf/fonksiyonu tekrar yazma — import et.
> **Yeni fonksiyon/tip ekleyebilirsin** ama mevcut imzayı DEĞİŞTİRME.
> Aşağıdaki tablolar, modüller yazıldıkça doldurulacak iskelet başlıklardır.

---

## src/core/ (Saf TS domain)

### core/Project
| Sınıf/Method | İmza | Açıklama |
|--------------|------|----------|
| _(yazılacak)_ | `Project` | Tek doğruluk kaynağı: timeline + medya referansları + ayarlar |

### core/Timeline
| Sınıf/Method | İmza | Açıklama |
|--------------|------|----------|
| _(yazılacak)_ | `TimelineModel` | Track/clip yapısı, kesme/trim/ripple saf mantığı |
| _(yazılacak)_ | `TimeCode` | Frame ↔ zaman dönüşümü (fps duyarlı) |

### core/Command (undo-redo)
| Sınıf/Method | İmza | Açıklama |
|--------------|------|----------|
| _(yazılacak)_ | `CommandHistory` | Tek komut geçmişi: do / undo / redo |

---

## src/engine/ (Rust köprüsü — Tauri command yüzeyi)
| Command | İmza | Açıklama |
|---------|------|----------|
| _(yazılacak)_ | `probe_media(path)` | Medya metadata (izole süreçte) |
| _(yazılacak)_ | `make_proxy(path)` | Proxy/thumbnail üretimi |
| _(yazılacak)_ | `render_frame(state, t)` | Tek frame render (önizleme) |
| _(yazılacak)_ | `encode(job)` | Export encode kuyruğu işi |

---

## src/features/
> Her feature kendi `service`/`model` fonksiyonlarını burada listeler (modül CLAUDE.md'siyle senkron).

| Feature | Export ettikleri (özet) |
|---------|--------------------------|
| timeline | _(yazılacak)_ — splitClip, trim, ripple, moveClip, snap |
| media-import | _(yazılacak)_ — importMedia, generateProxy, readMetadata |
| playback | _(yazılacak)_ — play, pause, seek, stepFrame |
| effects | _(yazılacak)_ — addEffect, reorderEffects, applyChain |
| audio | _(yazılacak)_ — mixdown, setGain, ducking |
| export | _(yazılacak)_ — queueExport, getProgress, cancelExport |
| project | _(yazılacak)_ — saveProject, loadProject, autosave |

---

## src/services/ (interface arkasında)
| Servis | Interface | Açıklama |
|--------|-----------|----------|
| account | `IAccountService` | giriş, lisans/abonelik seviyesi |
| plugins | `IPluginHost` | sandbox'lı eklenti yükleme |
| update | `IUpdateService` | imzalı otomatik güncelleme |
| telemetry | `ITelemetryService` | rıza-bağlı anonim metrik |

---

> **Oturum sonunda:** Yazdığın fonksiyonları yukarıdaki formatta bu dosyaya ekle. İmzayı netleştir, açıklamayı kısa tut.
