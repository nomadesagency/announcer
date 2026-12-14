# 🔊 Announcer: Claude işi bitirince sana sesli haber versin

Bu bir kurulum talimatıdır. Claude, aşağıdaki adımları sırayla uygula.

## Ne kuruluyor?
Mesajımın sonuna `finit.` yazdığımda sen işi bitirince bilgisayarım yüksek sesle, o session'da ne yaptığını tek cümleyle özetleyip "Bitirdim." diyecek. Ekrana bakmadan işin bittiğini anlamak için.

Örnek: *"Müşteri teklifi için üç sayfalık taslak hazırlandı. Bitirdim."*

## Adım 1 · Nerede çalıştığını anla
Kendi bağlamından hangi ortamda olduğunu belirle. Emin değilsen bana sor.
- **Claude Code (terminal, VS Code eklentisi veya masaüstü uygulamasının Code sekmesi):** Hepsi aynı kullanıcı dosyasını okur. Devam et.
- **Masaüstü uygulamasının Chat sekmesi:** CLAUDE.md okumaz ve komut çalıştıramaz. Dur ve bana şunu söyle: "Bu kurulum Chat sekmesinde çalışmaz, lütfen Code sekmesinde veya VS Code'da bu promptu tekrar ver."
- **Cowork oturumu:** Devam et, ama Adım 3'te dosyanın düz dosya olması şart.

## Adım 2 · İşletim sistemini tanı, sesi kontrol et
Ortamı kontrol et (`uname`, Windows'ta PowerShell) ve ona göre seç. VS Code'u WSL veya uzak sunucu üzerinden kullanıyorsam Linux satırını uygula.

| Sistem | Ses komutu kalıbı | Türkçe ses kontrolü |
|---|---|---|
| macOS | `say -v Yelda "METIN"` | `say -v '?' \| grep tr_TR` ile `Yelda` var mı bak. Yoksa: Sistem Ayarları → Erişilebilirlik → Sesli İçerik → Sistem Sesi → Sesleri Yönet → Türkçe (Yelda) indir |
| Windows | `powershell -NoProfile -Command "Add-Type -AssemblyName System.Speech; (New-Object System.Speech.Synthesis.SpeechSynthesizer).Speak('METIN')"` | Ayarlar → Saat ve dil → Konuşma bölümünden Türkçe ses ekle ve varsayılan ses yap (ör. Microsoft Tolga). Komut varsayılan sesi kullanır |
| Linux / WSL | `espeak-ng -v tr "METIN"` veya `spd-say -l tr "METIN"` | Hangisi kuruluysa onu kullan. İkisi de yoksa bana kurulum komutunu öner (ör. `sudo apt install espeak-ng`) ve onaysız kurma |

Türkçe ses kurulu değilse kuralı ekleme, eksiği bana söyle.

## Adım 3 · Kuralı yaz
Dosya (kullanıcı seviyesi, her projede geçerli):
- macOS / Linux / WSL: `~/.claude/CLAUDE.md`
- Windows: `%USERPROFILE%\.claude\CLAUDE.md`

Kurallar:
- Dosya varsa mevcut içeriğe dokunma, kuralı sonuna ekle. Yoksa oluştur.
- Dosya symlink veya hard link ise (Cowork bunları atlar) kuralı gerçek bir düz dosya olarak yaz ve bana haber ver.
- `settings.json`'a hook ekleme. Kural tek başına yeterli.

Eklenecek kural (METIN yerine Adım 2'deki kendi sistemimin komutunu yaz):

## Sesli bitiriş

`finit.` → İşi her zamanki gibi yürüt; işin sonunda son adım olarak Bash ile [Adım 2'den seçilen ses komutu, METIN = "[bu session'da yapılan işin tek cümlelik özeti]. Bitirdim."] çalıştır. Özet düz Türkçe, tek cümle; içinde tırnak ve özel işaret olmaz (komutu bozar). **Yalnız birebir eşleşme:** mesajda tam olarak `finit.` yazıyorsa (küçük harf, sonda nokta) tetiklenir; `finit`, `Finit`, `FINIT.` ya da cümle içinde geçen "finit" tetiklemez. Başka iş/ses komutu çalıştırılmaz, hook yoktur.

## Adım 3b · Codex de kullanıyor muyum? (kullanmıyorsam atla)
Bana sor: **"Bu bilgisayarda OpenAI Codex de kullanıyor musun?"** Evetse aynı kuralı Codex'in kullanıcı seviyesindeki talimat dosyasına da ekle:
- macOS / Linux / WSL: `~/.codex/AGENTS.md` · Windows: `%USERPROFILE%\.codex\AGENTS.md`
- Dosya varsa mevcut içeriğe dokunma, sonuna ekle; yoksa oluştur. İçinde zaten "Sesli bitiriş" bölümü varsa dur, bana göster.
- Kuralda "Bash ile" yerine "kabukta" yaz; komut aynıdır.
- Codex sandbox'ı ses komutuna izin sormak isteyebilir; ilk seferde onay vermemi söyle. (Bu davranış Codex sürümüne göre değişebilir.)

## Adım 4 · Bana haber ver
Kurulum bitince şunu yaz:

> ✅ Announcer kuruldu. Ortam: [terminal / VS Code / masaüstü Code sekmesi / Cowork] · Sistem: [macOS / Windows / Linux]. Kural [dosya yolu] içinde (Codex: [~/.codex/AGENTS.md ya da "kurulmadı"]). Yeni açtığın session'larda geçerli olur. Kullanım: herhangi bir görevin sonuna **`finit.`** yaz.

## Kullanım notları (bana göster)
- `finit.` tam bu şekilde yazılmalı: küçük harf, sonda nokta. `finit` ya da `Finit` çalışmaz.
- Bir görevin sonuna ekle. Örnek: *"Bu raporu özetle. finit."*
- Başka bilgisayarında da kullanacaksan bu promptu orada ayrıca ver. Dosya ve ses o makineye özel.
