# src/services/ — Dış Servisler Katmanı

## Görev
Dış dünyaya bakan servisler: hesap/lisans (account), eklenti host (plugins), otomatik güncelleme (update), telemetri (telemetry). Her biri **tek interface arkasında**.

## Stack
- TypeScript + (gerekiyorsa) Tauri command. SDK detayı interface arkasında gizli.

## Dışarıya Export Eder
- `IAccountService`, `IPluginHost`, `IUpdateService`, `ITelemetryService`
- Impl'ler (örn. `TauriUpdateService`) — feature'lar interface'i görür, impl'i değil.

## Kritik Kurallar
- **Tek interface arkasında.** SDK değişirse yalnızca bu katman değişir.
- **Güvenlik kuralları GUVENLIK.md'de** — bu katman onların uygulandığı yer:
  - account: lisans/özellik kapısı sunucu teyitli (§2.4)
  - plugins: sandbox + capability + imzalı manifest (§2.2)
  - update: imzalı paket, downgrade koruması (§2.3)
  - telemetry: rıza-bağlı, PII'siz (§2.6)
- **Secret saklama yok** — `.env` + `.gitignore`.

## YAPMA
- Feature/UI state'ini doğrudan tutma
- Lisans/özellik kapısını yalnızca istemcide açma
- İmzasız güncelleme/eklenti yükleme
- Rıza olmadan telemetri gönderme

## Bağımlılık Yönü
```
ui / features ──(interface)──→ services (BURADASIN)
```
> Bu katmanın `plugins/`, `update/`, `account/` alt klasörleri güvenlik agentının odağındadır.
