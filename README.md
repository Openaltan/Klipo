<p align="center">
  <img src="assets/klipo.png" width="96" alt="Klipo"/>
</p>

<h1 align="center">Klipo</h1>

<p align="center">Sadece klip almaya odaklı, oyuncu dostu ve hafif ekran kaydedici.</p>

---

Nvidia ShadowPlay, OBS ve Medal gibi araçların kayıt özelliğini *yan bir özellik*
olarak sunmasından sıkıldıysan Klipo tam sana göre: **tek işi var — klip almak.**
Maksimum performans, minimum kaynak.

## ✨ Özellikler

- **Instant Replay** — Arka planda her zaman son 60 saniyeyi tutar; bir tuşla kaydet.
- **Donanımsal kayıt** — NVIDIA **NVENC** (H.264 / HEVC); oyunun FPS'ine etkisi ~sıfır.
- **Ses** — Sistem sesi + mikrofon karışımı, seviyeleri ayarlanabilir.
- **Ekran görüntüsü** — Tek tuşla PNG.
- **Overlay hub** — Xbox Game Bar / GeForce tarzı, ekranın üzerine binen şık arayüz; klip galerisi, ayarlar.
- **Adaptif kaynak motoru** — RAM/NVENC/disk yükünü izleyip kaliteyi/tamponu dinamik ayarlar.
- **Akıllı klasörleme** — Steam/Xbox oyununu algılar, klipleri oyun adına göre düzenler.

## ⌨️ Kısayollar

| Tuş | İşlev |
|-----|-------|
| `Alt + K` | Overlay'i aç/kapat |
| `F10` | Son anı kaydet (Instant Replay) |
| `F9` | Manuel kayıt başlat/durdur |
| `F8` | Ekran görüntüsü al |

(Kısayollar overlay üzerinden değiştirilebilir.)

## 💻 Gereksinimler

- Windows 10 (1903+) veya Windows 11
- NVIDIA GPU (NVENC) — GeForce / RTX
- WebView2 Runtime (Windows 11'de hazır gelir)

## ⬇️ İndir & Kurulum

İki seçenek de **[Releases](../../releases)** sayfasında:

- **🛠️ Kurulum (önerilen)** — `Klipo-Setup-vX.exe`'yi indir ve çalıştır. Klipo'yu
  bilgisayarına kurar: Başlat menüsüne ekler, **Yüklü uygulamalar** listesinde
  görünür, isteğe bağlı **"Windows açılışında başlat"** seçeneği sunar ve tek
  tıkla kaldırılabilir.
- **📦 Taşınabilir (portable)** — `Klipo-vX-win64.zip`'i indir, çıkar ve
  `Klipo.exe`'yi çalıştır. Kurulum yok; klasörü olduğu gibi taşıyabilirsin.

> Her iki durumda da klipler varsayılan olarak **`Videolar\Klipo`** altına,
> ayarlar **`%LOCALAPPDATA%\Klipo`** altına kaydedilir (kayıt klasörünü ilk
> açılışta veya overlay'den değiştirebilirsin). Uygulama yeni bir sürüm
> yayınlandığında seni otomatik bilgilendirir.

---

<sub>Klipo kapalı kaynaktır; bu depo yalnızca sürüm dağıtımı ve güncelleme bildirimleri içindir.</sub>
