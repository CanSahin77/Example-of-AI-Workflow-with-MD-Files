# src/features/ — Özellik Modülleri Katmanı

## Görev
Editörün **özellikleri**: timeline düzenleme, medya içe aktarma, oynatma, efektler, ses, export, proje kaydet/yükle. Core'u kullanır; engine ve services'i **interface üzerinden** çağırır.

## Stack
- TypeScript. Core'u serbest kullanır; engine'i command/interface ile çağırır.

## Dışarıdan Çağırır
- `src/core/` — Project, Timeline, Command
- `src/engine/` (command yüzeyi) — render/encode/proxy
- `src/services/` (interface) — account/plugins/update

## Dışarıya Export Eder
- Her feature kendi servis fonksiyonlarını (örn. `splitClip`, `importMedia`, `queueExport`)
- UI'ın abone olacağı event/sinyaller (publish/subscribe)

## Kritik Kurallar
- **UI'ı BİLMEZ.** UI feature fonksiyonunu çağırır; feature UI'a referans tutmaz.
- **UI'ı haberdar etmek için event/sinyal kullan** — doğrudan veri itme.
- **Her feature ayrı klasörde**, kendi `CLAUDE.md` spec card'ıyla.
- **Test edilebilir tasarla** — büyük metod yerine küçük parçalar.

## YAPMA
- UI bileşeni importu
- Engine impl'ine sızma (sadece command yüzeyi)
- Bir feature başka feature'ın iç state'ine dokunma — public API üzerinden
- Tek devasa "Manager" sınıfı — küçük parçalara böl

## Yeni Feature Eklerken
1. `src/features/<Ad>/CLAUDE.md` aç (aşağıdaki şablon)
2. Saf mantığı core'a, yan etkiyi engine/services'e bırak
3. Public API minimum
4. Birim test yaz
5. `HANDOFF.md` güncelle
6. UI haberdar olacaksa event/sinyal ekle

## Modül CLAUDE.md Şablonu (kopyala-yapıştır)
```
# src/features/<Ad>/CLAUDE.md
## Modül: <Ad>
## Görev: <Tek cümle>
## Stack: TypeScript (+ engine command?)
## Dışarıdan Çağırır: core/<X>, engine/<Y>, services/<Z>
## Dışarıya Export Eder: <fonksiyon listesi>
## Kritik Kurallar:
- ...
## YAPMA:
- ...
```

## Bağımlılık Yönü
```
ui ──→ features (BURADASIN) ──→ core
                          └──→ engine / services (interface)
```
