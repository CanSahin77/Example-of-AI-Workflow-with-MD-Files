# src/services/plugins/CLAUDE.md

## Modül: plugins
## Görev: Üçüncü parti eklenti host'u — yükleme, **sandbox**, capability izin, imzalı manifest
## Stack: TypeScript + Tauri (izolasyon yüzeyi)
## Interface: IPluginHost
## Dışarıya Export Eder: loadPlugin(), grantCapability(), revokeCapability(), listPlugins()
## Kritik Kurallar (GUVENLIK.md §2.2 + ADR-005 — güvenlik agentı birincil odağı):
- Eklenti **varsayılan izinsiz**; dosya/ağ erişimi capability ile açıkça verilir
- Manifest **imzalı**; imza/karma doğrulanmadan yükleme YOK
- Eklenti editör state'ine **dar API yüzeyinden** erişir, doğrudan değil
- Sandbox kaçışı kapatılır; eklenti ana süreç yetkisi alamaz
## YAPMA:
- İmzasız/doğrulanmamış eklenti yükleme
- Capability'leri toptan açma
- Eklentiye doğrudan dosya sistemi/ağ verme
- Editör iç state'ini eklentiye açma

## Güvenlik Kontrol Listesi (en yüksek risk modülü)
- [ ] Manifest imzası doğrulanıyor mu?
- [ ] Capability varsayılan kapalı mı?
- [ ] Sandbox kaçış yüzeyi var mı?
- [ ] API yüzeyi dar mı?
