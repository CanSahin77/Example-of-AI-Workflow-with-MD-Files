# GUVENLIK.md — KURGU Siber Güvenlik Agentı Alanı

> **Bu dosya yalnızca Siber Güvenlik Agentı içindir.**
> Kod agentları bu dosyayı normal geliştirme işinde **AÇMAZ** (bkz. `CLAUDE.md` → "Güvenlik Agentı Sınırı").
> Burada kod yazma protokolü yoktur; tehdit modeli, güvenlik kuralları ve denetim akışı vardır.

---

## 1. Güvenlik Agentı Kimdir, Ne Yapar
KURGU'nun güvenlik incelemesi, kod yazan agenttan **ayrı** bir agent tarafından yürütülür:
- Statik tarama + tehdit modeli denetimi yapar.
- CRITICAL/HIGH bulguları triyaj eder, gerçek pozitif olanları ayıklar.
- Düzeltme rehberi üretir (kullanıcı isterse).
- Tarayıcı config ve workflow dosyalarını yönetir.

Kod agentları özellik üretir; bu agent **özelliğin güvenli olup olmadığına** bakar. İki rol birbirine karışmaz.

## 2. Tehdit Modeli (Video Editörüne Özgü)

### 2.1 Güvenilmeyen Medya Parse Etme — EN YÜKSEK RİSK
Kullanıcı internetten indirdiği rastgele video/ses/görsel dosyasını içe aktarır. Codec/konteyner parse etmek tarihsel olarak en çok CVE üreten yüzeydir (FFmpeg/demuxer açıkları).
- **Kural:** Decode/demux **izole alt süreçte** (sandbox) çalışır; çökme ana süreci düşürmez.
- **Kural:** Parse edilen metadata doğrudan komut/şablon stringine konmaz (injection).
- **Kural:** Dosya boyutu/çözünürlük/süre üst sınırları zorlanır (zip-bomb / decompression bomb muadili).
- **Kural:** Proxy/thumbnail üretimi de aynı sandbox politikasına tabidir.

### 2.2 Eklenti (Plugin) Sandbox
Üçüncü parti eklentiler keyfi kod taşıyabilir.
- **Kural:** Eklenti **yetenek (capability) bazlı** izinle çalışır — dosya sistemi/ağ erişimi varsayılan KAPALI.
- **Kural:** Eklenti manifesti imzalanır; imza/karma doğrulanmadan yüklenmez.
- **Kural:** Eklenti ana editör state'ine doğrudan değil, dar bir API yüzeyinden erişir.

### 2.3 Otomatik Güncelleme (Supply-Chain)
- **Kural:** Güncelleme paketleri **code signing** ile imzalanır; imza doğrulanmadan kurulum YOK.
- **Kural:** Güncelleme kanalı TLS + pin'lenmiş sertifika/anahtar.
- **Kural:** Downgrade saldırısına karşı sürüm monotonluğu kontrol edilir.

### 2.4 Lisans / Abonelik
- **Kural:** Özellik kapıları (premium export, 4K vb.) istemci tarafında körü körüne açılmaz; lisans doğrulaması sunucu tarafında teyit edilir.
- **Kural:** Lisans anahtarları loglanmaz, plaintext saklanmaz.

### 2.5 Bulut Senkron / Yükleme
- **Kural:** Proje dosyaları ve medya yüklenirken kimlik doğrulama + yetki kontrolü; kullanıcı kendi projesi dışına erişemez.
- **Kural:** Yükleme imzalı URL ile; sınırsız/dolaylı erişim yok.

### 2.6 Gizlilik / Telemetri (KVKK / GDPR)
- **Kural:** Telemetri varsayılan değil; açık **rıza akışı** (consent) ile açılır, opt-out saygı görür.
- **Kural:** Kişisel veri / proje içeriği analitiğe gönderilmez; yalnızca anonim kullanım metrikleri.
- **Kural:** Hata raporları (crash) PII sızdırmadan toplanır.

### 2.7 Sırlar (Secrets)
- **Kural:** Signing key, API key, lisans sunucu anahtarı **ASLA** repoda olmaz → `.env` + `.gitignore`.
- **Kural:** Keystore / signing key 3 yerde yedeklenir (offline USB, şifreli cloud, fiziksel).

## 3. Güvenlik Kontrol Listesi (her güvenlik denetiminde)
```
- [ ] Güvenilmeyen medya decode izole/sandbox'ta mı?
- [ ] Parse edilen metadata komut/şablona enjekte ediliyor mu?
- [ ] Eklenti yetenek izinleri varsayılan kapalı mı, imza doğrulanıyor mu?
- [ ] Güncelleme imzası doğrulanmadan kurulum engelleniyor mu?
- [ ] Lisans/özellik kapısı sadece istemciye mi güveniyor?
- [ ] Bulut erişiminde yetki (authorization) kontrolü var mı?
- [ ] Telemetri rıza akışına bağlı mı, PII sızıyor mu?
- [ ] Hardcoded secret / signing key var mı?
- [ ] Hata mesajları yol/sürüm/iç bilgi sızdırıyor mu?
```

## 4. Tarama Alanları
- OWASP (desktop + bağlı bulut servisleri)
- Hardcoded secret / credential adayları
- Medya parse / bellek güvenliği desenleri
- Eklenti sandbox kaçışı
- Güncelleme / supply-chain bütünlüğü
- Bağımlılık denetimi (npm + cargo)
- KVKK/GDPR telemetri uyumu

## 5. Bulgu Triyaj Akışı
1. CRITICAL bulgu var mı?
2. HIGH bulgular gerçek pozitif mi? (referans dosyayı incele, statik bulguyu mutlak doğru sayma)
3. False positive olanlar config/baseline ile ayrıldı mı?
4. Gerekli fix'ler testlerle birlikte mi? (kullanıcı onayıyla)

## 6. İlgili Dosyalar
- `.security-agent.yml` — tarayıcı config
- `.securityignore` — tarama dışı yollar
- `.github/workflows/ai-security-agent.yml` — push/PR sonrası otomatik tarama
- `.claude/commands/security-review.md` — `/security-review` slash command
- `SECURITY_AGENT_USAGE.md` — nasıl çalıştırılır

> **Hatırlatma:** Bu dosya kod agentının kapsamı dışındadır. Güvenlik analizi merkezidir; mükerrer token harcamasını önlemek için yalnızca güvenlik agentı buradan ilerler.
