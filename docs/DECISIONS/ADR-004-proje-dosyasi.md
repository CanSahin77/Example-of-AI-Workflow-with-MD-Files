# ADR-004: Proje Dosyası Formatı — `.kurgu` (JSON Konteyner)

**Durum:** Kabul edildi
**Tarih:** (iskelet)
**İlgili:** ADR-003, PRD §9

## Bağlam
Proje kaydet/yükle için dosya formatı gerekti. Seçenekler: binary format, gömülü medyalı tek dosya, yol referanslı JSON.

## Karar
`.kurgu` = **JSON manifest** + medyaya **yol referansları**. Medya dosyaya gömülmez.

## Gerekçe
- Okunabilir ve sürümlenebilir (git/diff dostu).
- Dosya hafif kalır; büyük medya kopyalanmaz.
- İleri/geri uyumluluk için `version` alanı + bilinmeyen alanları reddetmeyen okuyucu.

## Sonuç
- Medya taşınırsa "kayıp medya" yeniden bağlama (relink) akışı gerekir.
- `features/project` saveProject/loadProject + autosave bu formatı üretir/okur.
- Yükleme sırasında şema doğrulaması (bozuk dosya → erken, anlaşılır hata).
