# announcer

**TR:** Claude Code işi bitirince bilgisayardan sesli haber verir: o oturumda ne yaptığını tek cümleyle özetler ve "Bitirdim." der. Görevin sonuna `finit.` yazman yeter. Hook ya da yazılım kurulmaz, tek bir CLAUDE.md kuralı yazılır.

**EN:** Claude Code announces out loud when it finishes: a one-sentence summary of what it did, then "Bitirdim." (Turkish for "Done."). Add `finit.` at the end of a task. No hook or software is installed, only one CLAUDE.md rule. The prompt and the spoken text are in Turkish.

Örnek / Example: *"Müşteri teklifi için üç sayfalık taslak hazırlandı. Bitirdim."*

## Kurulum

Kurulumu Claude yapar. [PROMPT.md](PROMPT.md) dosyasının içeriği Claude'a verilir; Claude ortamını ve işletim sistemini tanır, sesi kontrol eder ve kuralı `~/.claude/CLAUDE.md` dosyasına yazar.

**1. Kopyala-yapıştır:** [PROMPT.md](PROMPT.md) dosyasını aç, sağ üstteki kopyala simgesine bas, Claude Code'a yapıştır.

**2. Tek satır:** Claude Code'a şunu yaz:

```
https://raw.githubusercontent.com/nomadesagency/announcer/main/PROMPT.md adresindeki talimatı oku ve uygula.
```

Talimatı önce kendin oku. Bir adresten gelen metni uygulatmadan önce ne yazdığını bilmek iyi bir alışkanlıktır.

## Kullanım

Herhangi bir görevin sonuna `finit.` ekle:

```
Bu raporu özetle. finit.
```

- Yalnız birebir `finit.` tetikler: küçük harf, sonda nokta. `finit`, `Finit`, `FINIT.` tetiklemez.
- Yeni açılan oturumlarda geçerlidir.
- Başka bilgisayarında da kullanacaksan promptu orada ayrıca ver. Kural ve ses o makineye özeldir.

## Nerede çalışır

| Ortam | Durum |
|---|---|
| macOS + VS Code (Claude Code) | Doğrulandı |
| Claude Code terminal, masaüstü uygulaması Code sekmesi | Aynı kullanıcı dosyasını okur, belgeye dayanır, ayrıca denenmedi |
| Windows, Linux / WSL | Standart ses komutlarına dayanır, denenmedi |
| Cowork | Belgeye dayanır, denenmedi (dosya düz dosya olmalı) |
| Masaüstü uygulaması Chat sekmesi | Çalışmaz: CLAUDE.md okumaz, komut çalıştıramaz |

Türkçe ses gerekir: macOS'ta `Yelda`, Windows'ta Türkçe konuşma sesi (ör. Microsoft Tolga), Linux'ta `espeak-ng`.

## Kaldırma

`~/.claude/CLAUDE.md` dosyasından `## Sesli bitiriş` bölümünü sil.

## Önce oku

- "Olduğu gibi" sunulur, garanti yoktur.
- Kural Claude'un talimatıdır, zorunlu bir ayar değildir. Claude her seferinde izlemeyebilir.
- Bağımsız bir projedir. Anthropic ile bağlantısı, onayı ya da desteği yoktur. "Claude" ve "Claude Code" Anthropic, PBC'nin ticari markalarıdır.

## Codex ile

OpenAI Codex de kullanıyorsan kurulum aynı kuralı `~/.codex/AGENTS.md` dosyasına da ekler. Codex'te de mesajın sonuna `finit.` yazınca iş bitince sesli haber gelir. Codex sandbox'ı ses komutu için ilk seferde onay isteyebilir.

## Lisans

[MIT](LICENSE)

## İletişim

Issues kapalıdır. [nomadesagency.com](https://nomadesagency.com)
