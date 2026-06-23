# Security Review

KURGU reposu için dedicated AI Security CodeReview Agent'ı çalıştır ve sonuçları özetle.

## Komut Davranışı
Kullanıcı `/security-review` çalıştırdığında:
1. Çalışma dizininin KURGU repo kökü olduğunu doğrula.
2. Güvenlik tarayıcısını `.security-agent.yml` config'i ile çalıştır.
3. `security_report.md` ve `.security_findings.json`'ı oku.
4. Özetle:
   - severity bazında toplam bulgu
   - önce CRITICAL ve HIGH
   - muhtemel false positive'ler
   - önerilen fix sırası
   - incelenecek tam dosya + satırlar

## Odak Alanları (KURGU'ya özgü — bkz. GUVENLIK.md)
- `src/engine/` — güvenilmeyen medya parse / FFmpeg köprüsü (en yüksek risk)
- `src/services/plugins/` — eklenti sandbox kaçışı
- `src/services/update/` — güncelleme imzası / supply-chain
- `src/services/account/` — lisans / yetki kontrolü
- telemetri → KVKK/GDPR rıza uyumu

## Önemli Kurallar
- Tarayıcıyı çalıştırmadan geniş manuel OWASP/KVKK incelemesine başlama.
- Statik bulguyu mutlak doğru sayma — HIGH/CRITICAL'ı gerçek pozitif demeden önce referans dosyayı incele.
- Kullanıcı açıkça istemedikçe kodu düzeltme.
- Bu komut **yalnızca güvenlik agentı** içindir; normal kod agentı çağırmaz.

## Beklenen Çıktılar
Tarayıcı şunları yazar: `security_report.md`, `.security_findings.json`
Bunlar yerel üretilmiş artefaktlardır ve git tarafından ignore edilir.
