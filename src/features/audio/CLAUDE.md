# src/features/audio/CLAUDE.md

## Modül: audio
## Görev: Ses miksaj — çoklu ses track'i, seviye otomasyonu, dalga formu, ducking
## Stack: TypeScript + engine command (mixdown)
## Dışarıdan Çağırır: engine (mixdown), core/Track (ses track verisi)
## Dışarıya Export Eder: mixdown(), setGain(), ducking(), getWaveform(), (audioChanged event)
## Kritik Kurallar:
- Dalga formu üretimi ağır → proxy/cache mantığı kullan
- Ducking eşikleri config'ten gelir
- Mixdown engine'de; feature orkestre eder
## YAPMA:
- Ses işleme matematiğini UI'da yapma
- Track state'ini Project dışında çoğaltma

## Güvenlik Kontrol Listesi
- [ ] Ses dosyası da güvenilmeyen medya — engine izolasyonu geçerli mi?
