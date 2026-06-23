# src/core/ — Saf Domain Katmanı

## Görev
Uygulamanın **saf iş mantığı ve veri modeli**: Project, Timeline, Track, Clip, TimeCode, Command/CommandHistory. Hiçbir dış dünyaya (UI, Tauri, FFmpeg) bağımlı değildir.

## Stack
- Saf TypeScript. `import` ile UI/Tauri/engine getirilmez.

## Dışarıdan Çağırır
- Hiçbir şeyi. Core kimseyi bilmez (altın kural).

## Dışarıya Export Eder
- `Project`, `TimelineModel`, `Track`, `Clip`, `TimeCode`
- `Command`, `CommandHistory` (undo-redo)
- Saf hesaplama fonksiyonları (kesme/trim/ripple matematiği)

## Kritik Kurallar
- **Hiçbir yan etki yok.** Dosya yazma, ağ, FFmpeg çağrısı, ekran çizme YOK.
- **Immutable state + komut** (ADR-003). Düzenleme = yeni state üreten komut.
- **TimeCode tek dönüşüm noktası** — frame↔zaman başka yerde hesaplanmaz.
- **Test ZORUNLU.** En kolay test edilen katman; her saf fonksiyonun testi olur.

## YAPMA
- `@tauri-apps/api`, React, FFmpeg importu (katman ihlali)
- State'i iki yerde tutma (Single Source of Truth)
- Stat/zaman sınırlarını başka katmanda tekrar uygulama

## Bağımlılık Yönü
```
ui ──→ features ──→ core (BURADASIN)   ← core geri dönmez
```
