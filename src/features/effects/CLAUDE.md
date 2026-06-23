# src/features/effects/CLAUDE.md

## Modül: effects
## Görev: Efekt/geçiş/filtre zinciri — klip başına sıralı efektler, GPU shader pass, parametre/keyframe
## Stack: TypeScript + engine command (GPU)
## Dışarıdan Çağırır: engine (shader pass), core/Clip (efekt zinciri verisi)
## Dışarıya Export Eder: addEffect(), removeEffect(), reorderEffects(), applyChain(), (effectsChanged event)
## Kritik Kurallar:
- Efekt parametreleri preset/keyframe ile; sabit değer gömme
- Zincir sırası anlamlı (sıralı uygulanır) — sıra core verisinde tutulur
- Geçişler iki klip arası; tek klip efektinden ayrı tutulur
## YAPMA:
- Shader/GPU detayını feature'a sızdırma (engine'in işi)
- Efekt state'ini UI'da tutma

## Güvenlik Kontrol Listesi
- [ ] Parametreler doğrulanıyor mu (geçersiz değer → güvenli varsayılan)?
