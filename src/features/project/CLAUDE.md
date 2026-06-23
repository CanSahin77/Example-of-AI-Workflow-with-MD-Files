# src/features/project/CLAUDE.md

## Modül: project
## Görev: `.kurgu` proje dosyası kaydet/yükle, autosave, sürüm/uyumluluk kontrolü
## Stack: TypeScript
## Dışarıdan Çağırır: core/Project (serileştirme), tüm features (state toplama)
## Dışarıya Export Eder: saveProject(), loadProject(), autosave(), relinkMedia(), (projectSaved/projectLoaded event)
## Kritik Kurallar:
- Format: JSON manifest + medya **yol referansı** (gömülü medya yok — ADR-004)
- `version` alanı + ileri/geri uyumluluk; bilinmeyen alan reddedilmez
- Yüklemede **şema doğrulaması** — bozuk dosya → erken, anlaşılır hata
- Autosave periyodik; kullanıcı verisi kaybolmaz
## YAPMA:
- Medyayı proje dosyasına gömme
- Doğrulamasız ham JSON yükleme (bozuk/zararlı dosya riski)
- Geçmiş sürümü sessizce bozacak şema değişikliği

## Güvenlik Kontrol Listesi
- [ ] Yüklenen dosya şema doğrulamasından geçiyor mu?
- [ ] Yol referansları path traversal'a açık mı?
