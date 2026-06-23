# src/features/playback/CLAUDE.md

## Modül: playback
## Görev: Önizleme oynatıcı — frame-accurate seek, oynat/duraklat, kare kare ilerleme, J-K-L
## Stack: TypeScript + engine command
## Dışarıdan Çağırır: engine/render_frame, core/TimeCode, core/Timeline (oynatma kafası state'i)
## Dışarıya Export Eder: play(), pause(), seek(frame), stepFrame(±1), (frameReady event)
## Kritik Kurallar:
- Frame-accurate: TimeCode core'dan, dönüşümü burada tekrar yapma
- Proxy varsa proxy'den render iste (hız) — PRD §3/§4
- Render isteği engine command yüzeyinden; impl'e dokunma
## YAPMA:
- Kendi timeline kopyanı tutma (Project tek kaynak)
- UI'a doğrudan referans (frameReady event ile haber ver)

## Güvenlik Kontrol Listesi
- [ ] Render isteği yalnızca tanımlı command yüzeyinden mi?
