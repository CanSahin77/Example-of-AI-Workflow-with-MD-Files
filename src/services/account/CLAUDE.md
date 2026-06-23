# src/services/account/CLAUDE.md

## Modül: account
## Görev: Giriş + abonelik/lisans seviyesi — özellik kapılarını (premium export vb.) yönetir
## Stack: TypeScript + Tauri command (güvenli depolama)
## Interface: IAccountService
## Dışarıdan Çağırır: lisans sunucusu (interface arkasında)
## Dışarıya Export Eder: signIn(), signOut(), getLicenseTier(), hasFeature(featureKey)
## Kritik Kurallar (GUVENLIK.md §2.4 — güvenlik agentı denetler):
- Özellik kapısı **sunucu teyitli**; istemciye körü körüne güvenme
- Lisans anahtarı **loglanmaz, plaintext saklanmaz**
- Token/oturum güvenli depoda (OS keychain), repoda değil
## YAPMA:
- Premium özelliği yalnızca istemci bayrağıyla açma
- Lisans anahtarını log/telemetriye yazma
- Secret'ı koda gömme (.env + .gitignore)

## Güvenlik Kontrol Listesi
- [ ] Özellik kapısı sunucu teyitli mi?
- [ ] Lisans anahtarı loglanıyor/saklanıyor mu?
- [ ] Oturum token'ı güvenli depoda mı?
