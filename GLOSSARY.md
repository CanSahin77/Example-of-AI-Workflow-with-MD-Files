# GLOSSARY — KURGU Terim Sözlüğü

> Bilinmeyen terim çıkınca önce buraya bak; yoksa ekle. Türkçe açıklama + somut örnek.

| Terim | Açıklama |
|-------|----------|
| **Timeline (zaman çizelgesi)** | Kliplerin zaman üzerinde dizildiği düzenleme alanı. Track'lerden oluşur. |
| **Track (iz)** | Üst üste binen katmanlar — video track'i, ses track'i. Her track ayrı klip dizisi tutar. |
| **Clip (klip)** | Timeline'a yerleştirilen tek medya parçası (bir videonun belirli bir aralığı). |
| **Frame (kare)** | Videonun tek görüntüsü. fps (saniyedeki kare) ile zamana dönüşür. |
| **Frame-accurate** | Tam kareye denk gelen hassasiyet — "23.5. kareye git" deyince tam orada durur. |
| **Seek (atlama)** | Oynatma kafasını belirli bir zamana/kareye taşımak. |
| **Scrub** | Fareyle timeline üzerinde gezerek önizleme yapmak. |
| **Trim** | Klibin baş/son ucunu kısaltıp uzatmak. |
| **Ripple** | Bir klibi silince/kısaltınca sonraki kliplerin boşluğu doldurmak için kayması. |
| **Snap** | Klip kenarlarının birbirine/oynatma kafasına yapışması. |
| **Proxy** | Ağır 4K medya yerine düzenlemeyi hızlandıran düşük çözünürlüklü geçici kopya. |
| **Thumbnail** | Klibin önizleme küçük resmi. |
| **Codec** | Videoyu sıkıştıran/açan algoritma (H.264, H.265 vb.). |
| **Demux/Demuxer** | Konteyner dosyadan (mp4) video/ses akışlarını ayıran bileşen. |
| **Encode/Decode** | Sıkıştırma (encode) / açma (decode). Export = encode. |
| **Render** | Efektler uygulanmış son görüntüyü hesaplama. |
| **Export** | Timeline'ı tek bir çıktı video dosyasına encode etme. |
| **Preset** | Hazır ayar paketi (örn. "YouTube 1080p"). |
| **LUT** | Renk dönüşüm tablosu (look-up table) — renk düzeltmede hazır "bakış". |
| **Ducking** | Konuşma gelince müziğin otomatik kısılması. |
| **FFmpeg** | Medya decode/encode için kullanılan açık kaynak motor. |
| **Tauri** | Rust çekirdekli, web arayüzlü masaüstü uygulama çatısı (Electron alternatifi). |
| **Command (komut)** | Bir düzenleme işlemini temsil eden nesne — undo-redo bunlar üzerinden çalışır. |
| **Sandbox** | İzole/kısıtlı çalışma alanı — güvenilmeyen medya/eklenti burada koşar. |
| **Capability (yetenek)** | Eklentiye açıkça verilen izin (dosya okuma, ağ vb.). Varsayılan kapalı. |
| **Code signing** | Yazılım/güncelleme paketinin dijital imzayla doğrulanması. |
| **ADR** | Architecture Decision Record — mimari karar kaydı (`docs/DECISIONS/`). |
