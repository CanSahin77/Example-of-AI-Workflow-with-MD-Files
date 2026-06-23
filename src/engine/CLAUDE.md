# src/engine/ — Medya Motoru Köprüsü (Rust + FFmpeg)

## Görev
Ağır medya işleri: metadata okuma, proxy/thumbnail üretimi, frame render, export encode. Rust tarafında (Tauri command) çalışır. **Güvenilmeyen medyayı izole süreçte** işler.

## Stack
- Rust + FFmpeg. JS tarafıyla yalnızca **tanımlı Tauri command yüzeyi** üzerinden konuşur.

## Dışarıya Export Eder (command yüzeyi — DAR tut)
- `probe_media(path)` — metadata (süre, fps, çözünürlük, codec)
- `make_proxy(path)` — proxy + thumbnail
- `render_frame(state, t)` — önizleme frame'i
- `encode(job)` — export encode işi

## Kritik Kurallar (Güvenlik — GUVENLIK.md §2.1 ile uyumlu)
- **Decode/demux izole süreçte (sandbox).** Çökme ana uygulamayı düşürmez.
- **Boyut/süre/çözünürlük üst sınırı** zorlanır (decompression bomb koruması).
- **Metadata → komut/şablon stringine enjekte edilmez** (injection).
- Command yüzeyi minimum; yeni command eklemeden önce gerçekten gerekli mi sor.

## YAPMA
- UI/feature state'ini doğrudan tutma — sadece command girdi/çıktısı.
- Command yüzeyini gereksiz genişletme.
- Güvenilmeyen medyayı ana süreçte parse etme.
- Bu katmanda güvenlik denetimi raporu üretme — o güvenlik agentının işi.

## Bağımlılık Yönü
```
features ──(interface/command)──→ engine (BURADASIN)
```
> Bu katman güvenlik agentının **birincil odağıdır** (`.security-agent.yml` focus_patterns).
