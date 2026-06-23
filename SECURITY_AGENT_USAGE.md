# AI Security Agent Usage — KURGU

Bu doküman, KURGU reposunda AI Security CodeReview Agent'ın nasıl çalıştırılacağını anlatır.

## 1. Ne İşe Yarar?
Güvenlik agentı KURGU reposunu statik olarak tarar ve rapor üretir:
- OWASP ve yetki riskleri
- hardcoded secret / signing key adayları
- medya parse / bellek güvenliği desenleri (bkz. `GUVENLIK.md` §2.1)
- eklenti sandbox kaçışı desenleri
- güncelleme / supply-chain bütünlüğü
- bağımlılık denetimi (npm + cargo)
- code-review için öncelikli CRITICAL/HIGH bulgular

Config dosyası: `.security-agent.yml`
Rapor çıktıları: `security_report.md`, `.security_findings.json` (her ikisi de `.gitignore` içinde — normalde commitlenmez).

## 2. Slash Command ile Çalıştırma
KURGU repo'sunda Claude Code slash command vardır:

```text
/security-review
```

Bu komut `.claude/commands/security-review.md`'den gelir. Tarayıcıyı çalıştırır, `security_report.md` ve `.security_findings.json`'ı okuyup CRITICAL/HIGH bulguları özetler. Terminal komutu değildir; Claude Code içinde mesaj olarak yazılır.

## 3. GitHub Actions Otomasyonu
Repo'da şu workflow vardır: `.github/workflows/ai-security-agent.yml`

Push veya pull request sonrası GitHub otomatik çalıştırır:
`Repository -> Actions -> AI Security Agent`

Workflow iki checkout yapar:
- `target/`: KURGU reposu (taranan kod)
- `security-agent/`: tarayıcı aracın kendi reposu

Scanner kendi reposunu taramaz; aracı oradan indirir, KURGU'yu tarar.

## 4. Severity Seçimi
- Günlük kontrol: `--severity HIGH` (sadece CRITICAL + HIGH)
- Detaylı temizlik: `--severity LOW` (CRITICAL/HIGH/MEDIUM/LOW — daha kalabalık)

## 5. Sonuç Nasıl Okunur?
- `security_report.md` — insan tarafından okunan rapor
- `.security_findings.json` — agentların parse ettiği makine çıktısı

İlk bakılacaklar:
1. CRITICAL bulgu var mı?
2. HIGH bulgular gerçek pozitif mi?
3. False positive olanlar config/baseline ile ayrıldı mı?
4. Fix'ler testlerle birlikte mi yapıldı? (kullanıcı onayıyla)

## 6. Non-Security Agent Kuralı
Normal kod (Claude/Codex) agentları her task'ta güvenlik/KVKK taraması yapmaz:
- feature/refactor/test/changelog işinde normal agent sadece kendi işini yapar
- push/PR sonrası güvenlik workflow'u çalışır
- kullanıcı güvenlik sonucu isterse rapor okunur
- CRITICAL/HIGH triyajı dedicated güvenlik agentının işidir

Detaylı tehdit modeli: `GUVENLIK.md`.
