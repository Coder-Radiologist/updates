# updates

SES / RadView / CQ masaüstü uygulamaları için sürüm bilgisi, remote config
ve güncelleme paketleri. Kaynak kod repoları private'tır; burada yalnızca
sürüm meta verisi ve derlenmiş/paketlenmiş dosyalar bulunur.

## Dosyalar

| Dosya | Uygulama |
|---|---|
| `ses.json` | SES (Tıbbi Ses Tanıma) |
| `radview.json` | RadView (DICOM Viewer) |
| `cq.json` | CQ (report_qc / ngram_extractor) |

Uygulamalar açılışta ilgili JSON'u
`https://raw.githubusercontent.com/Coder-Radiologist/updates/main/<app>.json`
adresinden çeker.

## JSON formatı

```json
{
  "app": "SES",
  "latest_version": "1.1.0",
  "min_version": "1.0.0",
  "release_notes": "Değişiklikler...",
  "download_url": "https://github.com/Coder-Radiologist/updates/releases/download/ses-v1.1.0/SES-v1.1.0.zip",
  "pip_install": false,
  "config": {
    "anthropic": { "send_temperature": false },
    "models_catalog": null
  }
}
```

- **latest_version** — mevcut sürümden büyükse kullanıcıya güncelleme önerilir.
- **min_version** — kullanıcının sürümü bundan küçükse güncelleme **zorunlu** olur
  (Güncelle veya Çıkış). Kritik API kırılmalarında bunu yükselt.
- **download_url** — bu repodaki Release asset'inin linki.
- **pip_install** — `true` ise güncelleme sonrası `pip install -r requirements.txt` çalıştırılır
  (bağımlılık değiştiyse aç).
- **config** — remote config; uygulama açılışta cache'ler, kod dağıtmadan davranış
  değiştirmek için kullanılır. Örn. `anthropic.send_temperature`, `models_catalog`
  (dolu ise `~/.medical_voice_app/models_catalog.json`'a yazılır → yeni modeller
  kod güncellemesi olmadan eklenebilir).

## Güvenlik (imzalı güncellemeler)

Bu repo public olduğu için istemciler buradaki hiçbir veriye körü körüne
güvenmez:

- `ses.json`'un tamamı (`signature` alanı hariç) **Ed25519** ile imzalıdır.
  Özel anahtar yalnızca geliştirici makinesindedir (`~/.ses_keys/`,
  hiçbir repoya konmaz); açık anahtar uygulamaya gömülüdür.
- İmza geçersiz/eksikse istemci dosyayı **tamamen yok sayar**
  (ne güncelleme önerir ne remote config uygular). Bu repo veya GitHub
  hesabı ele geçirilse bile imza üretilemeden istemcilere kod dağıtılamaz.
- İndirilen zip'in **SHA-256** özeti imzalı JSON'daki değerle doğrulanır;
  `download_url` yalnızca bu reponun Releases adresinden olabilir.
- `ses.json`'u elle düzenledikten sonra imzayı yenilemek için (SES reposunda):
  `python make_release.py --sign-only ses.json`

**Anti-rollback:** İstemciler gördükleri en yüksek `latest_version`'ı
kaydeder; daha eski (imzası geçerli olsa bile) bir JSON sunulursa yok
sayarlar — eski imzalı bir sürümün/config'in yeniden dağıtılması (replay)
mümkün değildir. Bunun sonucu: **bir sürümü geri çekmek için
`latest_version`'ı asla düşürme**; sorunlu sürümü düzeltip daha yüksek
numaralı yeni bir sürüm yayınla.

`radview.json` de aynı anahtarla imzalıdır (imzalama: RadView reposunda
`node scripts/make-release-info.mjs`, `--sign-only` ile yalnız imza
yenileme). Her JSON'daki `app` alanı imza kapsamındadır; istemciler kendi
uygulama adını doğrular — aynı anahtarla imzalı başka bir uygulamanın
dosyası bunun yerine konamaz. `cq.json` için mekanizma CQ'ya updater
eklenirken kurulacak.

## Yeni SES sürümü yayınlama

1. SES reposunda `version.py` içindeki `APP_VERSION`'ı artır.
2. `python make_release.py` → `SES-v<sürüm>.zip` üretir.
3. Release oluştur:
   ```
   gh release create ses-v<sürüm> SES-v<sürüm>.zip --repo Coder-Radiologist/updates --title "SES v<sürüm>" --notes "..."
   ```
4. Bu repodaki `ses.json`'da `latest_version`, `download_url` ve `release_notes`'u
   güncelleyip push'la. (Zorunlu güncelleme gerekiyorsa `min_version`'ı da yükselt.)
