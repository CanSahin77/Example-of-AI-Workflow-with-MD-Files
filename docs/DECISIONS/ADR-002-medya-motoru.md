# ADR-002: Medya Motoru — FFmpeg, İzole Süreçte

**Durum:** Kabul edildi
**Tarih:** (iskelet)
**İlgili:** ADR-001, GUVENLIK.md §2.1

## Bağlam
Decode/encode ve metadata okuma için medya motoru lazım. Kendi codec'imizi yazmak hem gereksiz hem güvenlik açısından riskli. Ayrıca güvenilmeyen medya parse etmek tarihsel olarak en çok açık üreten yüzey.

## Karar
- Medya işleri **FFmpeg** ile yapılır.
- Güvenilmeyen medyanın decode/demux işlemi **ana süreçten ayrı, izole bir süreçte (sandbox)** çalışır.

## Gerekçe
- FFmpeg olgun, geniş format desteği, test edilmiş.
- İzolasyon: bozuk/zararlı medya çökme yaratsa bile ana uygulamayı ve kullanıcı projesini düşürmez.
- Boyut/süre/çözünürlük sınırları decompression-bomb türü saldırıları sınırlar.

## Sonuç
- Engine command yüzeyi dar: `probe_media`, `make_proxy`, `render_frame`, `encode`.
- Parse edilen metadata doğrudan komut/şablon stringine konmaz (injection koruması).
- Bu alan güvenlik agentının birincil odağıdır (`.security-agent.yml` focus_patterns).
