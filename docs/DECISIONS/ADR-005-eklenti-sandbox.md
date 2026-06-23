# ADR-005: Eklenti Sandbox — Yetenek Bazlı İzin

**Durum:** Önerildi — Faz 4'te netleşecek
**Tarih:** (iskelet)
**İlgili:** GUVENLIK.md §2.2, PRD §10

## Bağlam
Üçüncü parti eklentiler keyfi kod taşıyabilir; bu en büyük supply-chain risklerinden biri. Eklenti gücü ile güvenlik arasında denge gerekiyor.

## Karar (öneri)
- Eklentiler **varsayılan olarak izinsiz** çalışır.
- Dosya sistemi / ağ erişimi gibi yetenekler **capability** olarak açıkça verilir.
- Eklenti manifesti **imzalanır**; imza/karma doğrulanmadan yüklenmez.
- Eklenti, editör state'ine doğrudan değil **dar bir API yüzeyinden** erişir.

## Gerekçe
- Saldırı yüzeyini en aza indirir; kullanıcı neye izin verdiğini bilir.
- İmza doğrulama sahte/değiştirilmiş eklentiyi eler.

## Sonuç
- `services/plugins` (`IPluginHost`) sandbox + capability + imza doğrulamasını uygular.
- Bu karar netleşince ADR güncellenir; güvenlik agentı `services/plugins/` odağında denetler.
