# src/features/export/CLAUDE.md

## Modül: export
## Görev: Render/encode kuyruğu — format presetleri, arka plan encode, ilerleme, iptal
## Stack: TypeScript + engine command
## Dışarıdan Çağırır: engine/encode, core/Timeline (encode edilecek state), services/account (lisans seviyesi)
## Dışarıya Export Eder: queueExport(), getProgress(), cancelExport(), (exportProgress event)
## Kritik Kurallar:
- Format presetleri config; "1080p H.264" gibi ayar koda gömülmez (PRD §8)
- Encode arka planda + iptal edilebilir; UI'ı event ile besle
- **Premium presetler lisans seviyesine bağlı** — kapıyı yalnızca istemcide açma, account servisinden teyit al (GUVENLIK.md §2.4)
## YAPMA:
- Lisans kontrolünü atlayıp premium export açma
- Encode'u senkron/UI thread'inde çalıştırma
- Engine impl'ine dokunma

## Güvenlik Kontrol Listesi
- [ ] Özellik kapısı sunucu teyitli mi?
- [ ] Çıktı yolu kullanıcı kontrolünde, path traversal var mı?
