# src/services/update/CLAUDE.md

## Modül: update
## Görev: İmzalı otomatik güncelleme — paket indirme, imza doğrulama, kurulum, downgrade koruması
## Stack: TypeScript + Tauri updater
## Interface: IUpdateService
## Dışarıya Export Eder: checkForUpdate(), downloadUpdate(), applyUpdate()
## Kritik Kurallar (GUVENLIK.md §2.3 — supply-chain, güvenlik agentı denetler):
- **Code signing zorunlu**; imza doğrulanmadan kurulum YOK
- Güncelleme kanalı TLS + pin'lenmiş sertifika/anahtar
- **Downgrade koruması**: sürüm monotonluğu kontrol edilir
- Signing key repoda olmaz; 3 yerde yedeklenir (offline USB, şifreli cloud, fiziksel)
## YAPMA:
- İmzasız paket kurma
- Sürüm kontrolünü atlama (downgrade saldırısı)
- Güncelleme URL'sini doğrulamadan kullanma
- Signing key'i commit etme

## Güvenlik Kontrol Listesi
- [ ] İmza doğrulanmadan kurulum engelleniyor mu?
- [ ] Downgrade koruması var mı?
- [ ] Kanal TLS + pinning mi?
- [ ] Signing key repoda mı? (olmamalı)
