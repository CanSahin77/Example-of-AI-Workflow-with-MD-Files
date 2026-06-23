# ADR-003: Timeline Veri Modeli — Immutable + Komut Geçmişi

**Durum:** Kabul edildi
**Tarih:** (iskelet)
**İlgili:** ARCHITECTURE.md (Single Source of Truth)

## Bağlam
Timeline düzenleme (kesme, trim, ripple, taşıma) güvenilir undo-redo ister ve test edilebilir olmalı. State'in iki yerde tutulması tutarsızlık üretir.

## Karar
- Timeline state'i **immutable**; her düzenleme bir **Command** üretir.
- Undo-redo tek bir `CommandHistory` üzerinden yürür.

## Gerekçe
- Single Source of Truth: UI, oynatıcı, export hep aynı `Project`'ten okur.
- Saf fonksiyonel düzenleme → birim test kolay (girdi state + komut = beklenen state).
- Güvenilir undo-redo (her komut tersine çevrilebilir).

## Sonuç
- `core/Timeline` ve `core/Command` saf TS; UI/engine bilmez.
- Performans için büyük yapılar yapısal paylaşımla (structural sharing) kopyalanır.
