<p align="center">
  <img src="assets/klipo.png" width="96" alt="Klipo"/>
</p>

<h1 align="center">Klipo</h1>

<p align="center">
  <b>Lightweight game clip recorder for Windows (NVIDIA NVENC)</b><br/>
  Sadece klip almaya odaklı, oyuncu dostu ve hafif ekran kaydedici
</p>

<p align="center">
  <a href="../../releases/latest">⬇️ Download / İndir</a> ·
  <a href="#english">English</a> ·
  <a href="#türkçe">Türkçe</a>
</p>

---

## English

Tired of ShadowPlay, OBS and Medal treating clipping as a side feature? Klipo does
**one thing — save clips** — with as little CPU, RAM and FPS cost as possible.

### Features

- **Instant Replay** — always keeps the last 15–120 seconds in memory; one key saves it.
- **Hardware encoding** — NVIDIA **NVENC** (H.264 / HEVC), zero-copy from the GPU; near-zero FPS impact.
- **Audio** — system sound + microphone mix with adjustable levels.
- **Screenshots** — one key, PNG.
- **Overlay hub** — Game Bar style overlay with a clip gallery, tags, folders and settings.
- **Automatic game detection** — Steam, Xbox, Riot, Epic, EA, Ubisoft, GOG, Battle.net, Roblox and any fullscreen game; clips are sorted into one folder per game.
- **Adaptive resource engine** — watches RAM / NVENC / disk and adjusts bitrate and buffer (Performance or Quality preset).
- **Self-healing** — recovers from driver resets and frozen capture, keeps a detailed log (`%LOCALAPPDATA%\Klipo\klipo.log`).
- **One-click updates** — silent, no admin rights needed.

### Hotkeys

| Key | Action |
|-----|--------|
| `Alt + K` | Open / close the overlay |
| `F10` | Save the last moments (Instant Replay) |
| `F9` | Start / stop manual recording |
| `F8` | Screenshot |

Hotkeys can be changed from the overlay.

### Requirements

- Windows 10 (1903+) or Windows 11
- NVIDIA GeForce / RTX GPU (NVENC)
- WebView2 Runtime (built into Windows 11)

### Install

Both options are on the **[Releases](../../releases/latest)** page:

- **Installer (recommended)** — `Klipo-Setup-vX.exe`: per-user install, no admin prompt, Start menu entry, optional "start with Windows", clean uninstall.
- **Portable** — `Klipo-vX-win64.zip`: unzip and run `Klipo.exe`.

Clips go to `Videos\Klipo` by default (changeable), settings to `%LOCALAPPDATA%\Klipo`.

### Feedback

Found a bug or have an idea? Open an [issue](../../issues). Attaching `%LOCALAPPDATA%\Klipo\klipo.log` helps a lot.

<sub>Klipo is closed source; this repository is for releases and update notifications. © 2026 Altan. All rights reserved.</sub>

---

## Türkçe

Nvidia ShadowPlay, OBS ve Medal gibi araçların kayıdı *yan özellik* olarak sunmasından
sıkıldıysan Klipo tam sana göre: **tek işi var — klip almak.** Maksimum performans, minimum kaynak.

### Özellikler

- **Instant Replay** — arka planda her zaman son 15–120 saniyeyi tutar; tek tuşla kaydet.
- **Donanımsal kayıt** — NVIDIA **NVENC** (H.264 / HEVC), görüntü GPU'dan kopyalanmadan kodlanır; FPS'e etkisi ~sıfır.
- **Ses** — sistem sesi + mikrofon karışımı, seviyeleri ayarlanabilir.
- **Ekran görüntüsü** — tek tuşla PNG.
- **Overlay hub** — Game Bar tarzı arayüz: klip galerisi, etiketler, klasörler, ayarlar.
- **Otomatik oyun tanıma** — Steam, Xbox, Riot, Epic, EA, Ubisoft, GOG, Battle.net, Roblox ve tam ekran her oyun; klipler oyun adına göre klasörlenir.
- **Adaptif kaynak motoru** — RAM / NVENC / disk yükünü izleyip bitrate'i ve tamponu ayarlar (Performans veya Kalite hazır ayarı).
- **Kendini toparlar** — sürücü sıfırlanmasından ve donan yakalamadan kurtulur, detaylı günlük tutar (`%LOCALAPPDATA%\Klipo\klipo.log`).
- **Tek tıkla güncelleme** — sessiz, yönetici izni istemez.

### Kısayollar

| Tuş | İşlev |
|-----|-------|
| `Alt + K` | Overlay'i aç/kapat |
| `F10` | Son anı kaydet (Instant Replay) |
| `F9` | Manuel kayıt başlat/durdur |
| `F8` | Ekran görüntüsü al |

Kısayollar overlay üzerinden değiştirilebilir.

### Gereksinimler

- Windows 10 (1903+) veya Windows 11
- NVIDIA GeForce / RTX ekran kartı (NVENC)
- WebView2 Runtime (Windows 11'de hazır gelir)

### İndir ve kur

İki seçenek de **[Releases](../../releases/latest)** sayfasında:

- **Kurulum (önerilen)** — `Klipo-Setup-vX.exe`: yönetici izni istemeden kurar, Başlat menüsüne ekler, isteğe bağlı "Windows açılışında başlat", tek tıkla kaldırılır.
- **Taşınabilir** — `Klipo-vX-win64.zip`: çıkar ve `Klipo.exe`'yi çalıştır.

Klipler varsayılan olarak `Videolar\Klipo` altına (değiştirilebilir), ayarlar `%LOCALAPPDATA%\Klipo` altına kaydedilir.

### Geri bildirim

Hata mı buldun, fikrin mi var? Bir [issue](../../issues) aç. `%LOCALAPPDATA%\Klipo\klipo.log` dosyasını eklersen çok yardımcı olur.

<sub>Klipo kapalı kaynaktır; bu depo yalnızca sürüm dağıtımı ve güncelleme bildirimleri içindir. © 2026 Altan. Tüm hakları saklıdır.</sub>
