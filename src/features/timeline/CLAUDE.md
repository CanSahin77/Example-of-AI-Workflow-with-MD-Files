# src/features/timeline/CLAUDE.md

## Modül: timeline
## Görev: Zaman çizelgesi düzenleme — kesme, trim, ripple, klip taşıma, snap, undo-redo entegrasyonu
## Stack: TypeScript (saf mantık core'da, feature orkestrasyon)
## Dışarıdan Çağırır: core/Timeline, core/Command, core/TimeCode
## Dışarıya Export Eder: splitClip(), trim(), ripple(), moveClip(), snap(), (UI için timelineChanged event)
## Kritik Kurallar:
- Düzenleme = core'da Command üret; state'i burada elle değiştirme
- Undo-redo tek `CommandHistory` üzerinden (ADR-003)
- TimeCode dönüşümünü core'dan al, burada tekrar hesaplama
- Snap eşikleri preset/config'ten gelir, sabit gömme
## YAPMA:
- UI bileşeni importu
- Timeline state'ini ikinci bir yerde tutma
- Render/encode'u doğrudan çağırma (playback/export feature'larının işi)

## Güvenlik Kontrol Listesi
- [ ] Saf mantık core'da mı, yan etki yok mu?
- [ ] State tek kaynaktan mı (Project)?
