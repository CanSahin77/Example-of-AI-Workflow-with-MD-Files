# src/ui/ — Arayüz Katmanı (React)

## Görev
Görsel katman: editör layout'u, timeline bileşeni, önizleme oynatıcı, medya havuzu, efekt paneli, export diyaloğu, ayarlar. Yalnızca görsel mantık.

## Stack
- React + TypeScript. Feature'ları çağırır, sonuçları gösterir.

## Dışarıdan Çağırır
- `src/features/` — özellik fonksiyonları + event'lere abonelik

## Kritik Kurallar
- **İş mantığı YOK.** Hesaplama/kurgu mantığı feature/core'a aittir.
- Feature event'lerine **abone ol**, doğrudan state çekiştirme.
- **Mevcut faz:** Arka plan (mantık) önce. UI bilerek kaba/kalıp; "daha güzel olur" önerileri şimdilik kapsam dışı. Önce mantık sağlam otursun.
- UI testi sonraki faza kadar **manuel**.

## YAPMA
- Core/feature mantığını UI bileşenine taşıma
- Engine command'ını doğrudan UI'dan çağırma (feature üzerinden geç)
- Timeline state'ini UI içinde ayrıca tutma (Single Source of Truth: `Project`)

## Bağımlılık Yönü
```
ui (BURADASIN) ──→ features ──→ core
```
