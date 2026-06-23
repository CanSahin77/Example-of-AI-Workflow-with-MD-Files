# ADR-001: Tauri (Electron Değil)

**Durum:** Kabul edildi
**Tarih:** (iskelet)
**İlgili:** ARCHITECTURE.md

## Bağlam
Çapraz platform masaüstü video editörü için uygulama çatısı gerekti. Adaylar: Electron, Tauri, native (Qt).

## Karar
**Tauri** + Rust çekirdek + React/TypeScript arayüz.

## Gerekçe
- Çok daha küçük binary ve düşük bellek (Electron Chromium taşır).
- Yetenek (capability) bazlı güvenlik modeli — eklenti/IPC yüzeyi daraltılabilir.
- Ağır medya işi için native Rust köprüsü performans avantajı.
- Web teknolojisiyle hızlı UI geliştirme korunur.

## Sonuç
- Rust tarafı ekip için yeni → JS↔Rust command yüzeyi **dar ve tanımlı** tutulur.
- Engine (medya) bu köprünün arkasında izole edilir (bkz. ADR-002, GUVENLIK.md §2.1).
