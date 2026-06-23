# src/features/media-import/CLAUDE.md

## Modül: media-import
## Görev: Medya içe aktarma — metadata okuma, proxy/thumbnail üretimi, medya havuzuna ekleme
## Stack: TypeScript + engine command
## Dışarıdan Çağırır: engine/probe_media, engine/make_proxy, core/Project (medya referansı)
## Dışarıya Export Eder: importMedia(), generateProxy(), readMetadata(), (mediaImported event)
## Kritik Kurallar:
- **Güvenilmeyen medya engine'de izole parse edilir** (GUVENLIK.md §2.1) — burada ham parse YAPMA
- Boyut/süre/çözünürlük sınırlarını uygula (engine zorlar, feature kontrol eder)
- Medya dosyaya gömülmez; Project'e **yol referansı** yazılır (ADR-004)
- Bozuk medya → anlaşılır hata, çökme yok
## YAPMA:
- Medyayı ana süreçte/JS tarafında decode etme
- Parse edilen metadata'yı komut/şablon stringine doğrudan koyma (injection)
- Medyayı proje dosyasına gömme

## Güvenlik Kontrol Listesi (kritik modül — güvenlik agentı odağı)
- [ ] Decode engine'de izole mi?
- [ ] Metadata enjeksiyona açık mı?
- [ ] Dosya boyutu/süre sınırı var mı?
