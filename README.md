<p align="center">
  <img src="icons/icon-192.png" width="120" height="120" alt="Zelzele">
</p>

<h1 align="center">Zelzele</h1>

<p align="center">
  Türkiye'deki depremleri harita üzerinde takip eden, telefonda ve bilgisayarda
  çalışan bir uygulama.<br>
  Veri <b>AFAD</b> ve <b>Kandilli Rasathanesi</b>'nden gelir.
</p>

<p align="center">
  <a href="https://kamilsaim.github.io/zelzele/"><b>Uygulamayı aç &rarr;</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/kamilsaim/zelzele/releases/latest/download/zelzele.apk"><b>Android APK indir</b></a>
</p>

<p align="center">
  <a href="https://github.com/kamilsaim/zelzele/releases/latest">
    <img alt="Son surum" src="https://img.shields.io/github/v/release/kamilsaim/zelzele?label=s%C3%BCr%C3%BCm&color=0ea5e9"></a>
  <a href="https://github.com/kamilsaim/zelzele/releases/latest/download/zelzele.apk">
    <img alt="APK indirme" src="https://img.shields.io/github/downloads/kamilsaim/zelzele/total?label=apk%20indirme&color=22c55e"></a>
  <a href="https://github.com/kamilsaim/zelzele/actions/workflows/update-data.yml">
    <img alt="Veri guncelleme" src="https://img.shields.io/github/actions/workflow/status/kamilsaim/zelzele/update-data.yml?label=veri&color=a855f7"></a>
  <img alt="Bagimliliksiz" src="https://img.shields.io/badge/derleme-yok-64748b">
</p>

<p align="center">
  <sub>Kurulum gerektirmez, hesap istemez, reklam yok. Veri 5 dakikada bir tazelenir.</sub>
</p>

## Ne yapar

- **Özet ekranı** — açılışta son deprem, günün rakamları ve çevrendekiler tek bakışta
- **Harita** — depremler büyüklüğe göre boyutlanır ve renklenir, son 30 dakikadakiler yanıp söner
- **Isı haritası** — depremlerin nerede yoğunlaştığını gösterir; fay zonları kendiliğinden ortaya çıkar
- **Liste ve filtre** — zaman aralığı, en az büyüklük, yer/il araması, en yeni / en büyük / en yakın sıralaması
- **Analiz** — zaman dağılımı, en sık deprem olan iller, büyüklük ve derinlik dağılımı, en büyük depremin artçıları
- **Konum** — izin verirsen depremlerin sana uzaklığını hesaplar
- **Arka plan bildirimi** — uygulama kapalıyken de bildirim. Üç kural: Türkiye geneli eşiği,
  yakınımdaki depremler (yarıçap), takip ettiğim şehirler
- **Şehir takibi** — 81 ilden seçtiklerinde deprem olduğunda haber verir
- **Ayrıntı sayfası** — koordinat, ölçek, artçılar ve paylaşma; telefonda geri tuşuyla kapanır
- **PWA** — ana ekrana eklenir, tam ekran açılır, internetsizken son veriyi gösterir

Telefonda alt menüyle beş ekran arasında geçilir (Özet, Harita, Liste, Analiz, Ayarlar);
bilgisayarda harita solda kalır, aynı ekranlar sağ panelde sekme olur.

## Veri nereden geliyor

İki kaynak paralel denenir; ikisi de tutarsa kayıtlar birleştirilip aynı deprem
tekilleştirilir (90 sn / 20 km / 1.0 büyüklük eşiği).

| Kaynak | Kapsam | Kim tazeler |
|---|---|---|
| Canlı akış (`zlzl-push?action=feed`) | Son 24 saat | Push sunucusu, 5 dakikada bir |
| `data/latest.json` | Son 30 gün | GitHub Actions — pratikte 3–7 saatte bir |

İkisi de AFAD ve Kandilli'yi sunucu tarafında okur. Tarayıcıdan bu kurumlara doğrudan
gidilmez: AFAD tarayıcı isteğini başka alan adına yönlendirip reddediyor, önceden
kullanılan Kandilli aynası (`api.orhanayd.com`) kapandı.

Yani son 24 saat en fazla ~5 dakika, daha eskisi birkaç saat gecikmeli olabilir.
Canlı akış düşerse uygulama depo verisiyle çalışmaya devam eder, hiçbir durumda boş kalmaz.

`.github/workflows/update-data.yml` `scripts/fetch-quakes.mjs`'i çalıştırır: AFAD'ın
JSON ucundan ve KOERI'nin metin listesinden son 30 günü çeker, birleştirir,
`data/latest.json`'a yazar ve değişiklik varsa commit'ler.

## Telefonda kullanma

**iOS:** Safari'de siteyi aç → Paylaş → *Ana Ekrana Ekle*. Arka plan bildirimi iOS'ta
**yalnızca** böyle kurulmuş uygulamada çalışır — bu Apple'ın şartı, aşılamıyor.
Uygulama bunu tespit edip Ayarlar sekmesinde açıklıyor.

**iPhone uygulaması:** Yerel SwiftUI uygulaması, ayrı depo `kamilsaim/zelzele-ios-yerel`
(`E:\ksaim\claude programlar\zelzele-ios-yerel`). Capacitor kabuğu App Store'da 4.3 reddi
alınca bırakıldı (Aralık 2026). Bildirim APNs ile gelir — ayrıntı `worker/README.md` →
"iPhone uygulaması (APNs)". Uygulama bu depodaki `data/latest.json` arşivini de okur.

**Tanıtım + gizlilik sitesi:** `zelzele-site/` (Cloudflare Workers, `zelzele.kamilsaim.com`;
yayınlama: o klasörde `npx wrangler@4 deploy`).

**Android:** Chrome'da siteyi aç → *Ana ekrana ekle* (veya Ayarlar sekmesindeki **Ekle**
düğmesi).

**APK:** [zelzele.apk](https://github.com/kamilsaim/zelzele/releases/latest/download/zelzele.apk)
— Play Store dışından kurulur, ilk açılışta "bilinmeyen kaynak" izni istenir. Ayarlar
sekmesinde de indirme bağlantısı var.

APK ince bir kabuktur, kendi kodu yoktur: siteyi **TWA** (Trusted Web Activity) ile,
Chrome motoruyla ve adres çubuğu olmadan açar. İçerik sunucudan geldiği için web tarafı
değiştiğinde yeni APK yayımlamaya gerek yoktur — uygulama kendini tazeler.

<details>
<summary>Neden TWA, neden WebView değil</summary>

Uygulamanın en kritik özelliği arka plan bildirimi. Push, service worker üzerinden
çalışır; WebView'de (dolayısıyla Capacitor'da) service worker push desteği **yoktur**.
Kabuğu WebView'e çevirmek bildirimi komple kırar ve sunucu tarafını FCM'e taşımayı
gerektirirdi. TWA'da site gerçek Chrome içinde koştuğu için buradaki Supabase + VAPID
düzeni hiç değişmeden çalışır.

Bunun bir bedeli var: TWA'nın adres çubuğunu gizlemesi için site ile uygulamanın
birbirini doğrulaması gerekir. Doğrulama alan adı düzeyindedir, bu yüzden beyan dosyası
bu depoda değil, kök depoda durur:
`https://kamilsaim.github.io/.well-known/assetlinks.json`

</details>

## Fay hatları katmanı

Haritadaki fay hattı düğmesi `data/faults.geojson` dosyasını arar. MTA'nın Diri Fay
Haritası'ndan indirdiğin GeoJSON'u bu isimle koyarsan katman açılır; dosya yoksa düğme
uyarı verip geçer. Çizgi özelliklerinde `name` veya `FAY_ADI` alanı varsa popup'ta gösterilir.

## Dosyalar

```
index.html                        işaretleme ve stiller
js/config.js                      sabitler (renkler, eşikler, push ucu, il listesi)
js/util.js                        genel yardımcılar (zaman, mesafe, depo, toast)
js/state.js                       paylaşılan durum ve modüller arası olay yolu
js/data.js                        canlı akış + depo verisini birleştiren veri katmanı
js/map.js                         Leaflet haritası, işaretçiler, ısı haritası, fay katmanı
js/list.js                        filtreleme ve deprem listesi
js/analysis.js                    istatistik kartları ve SVG grafikler
js/notify.js                      yerel uyarı + push aboneliği
js/home.js                        özet ekranı
js/safearea.js                    iOS alt menü dolgusu (güvenli alan ölçümü)
js/detail.js                      deprem ayrıntı sayfası
js/app.js                         ekran yönlendirmesi ve tüm arayüz olayları
sw.js                             service worker — önbellek + push alıcısı
manifest.json                     PWA tanımı
gizlilik.html                     gizlilik politikası (App Store bu adresi ister)
scripts/fetch-quakes.mjs          AFAD + KOERI çekici, bağımlılıksız Node
scripts/serve.mjs                 geliştirme sunucusu
worker/                           push sunucusu (Supabase Edge Function; Web Push + iPhone için APNs) — kendi README'si var
.github/workflows/update-data.yml 30 günlük veriyi tazeleyen iş (cron */5, pratikte saatler)
data/latest.json                  üretilen veri (workflow yazar)
icons/                            uygulama simgesi (192 ve 512) — logo burada
```

Modüller birbirini doğrudan çağırmak yerine `state.js` üzerindeki olay yolunu kullanır
(`emit` / `on`), böylece harita listeyi, liste haritayı import etmek zorunda kalmaz.

## Sınırlar

- GitHub Actions cron'u `*/5` yazılı olsa da GitHub onu ölçüp 3–7 saatte bir
  çalıştırıyor. Bu yüzden son 24 saat canlı akıştan gelir; depo yalnızca geçmiş içindir.
- Canlı akış Supabase'e bağlı. Supabase düşerse uygulama depo verisine geri döner,
  o zaman en yeni kayıt saatlerce geride kalabilir.
- İlk yayınlanan büyüklükler kurumlar tarafından sonradan revize edilir.

## Test

```bash
node worker/webpush.test.mjs   # push şifrelemesi ve VAPID imzası
node worker/apns.test.mjs      # iPhone uygulaması: APNs JWT'si, sandbox geçişi, ölü jeton
node js/safearea.test.mjs      # alt menü dolgu kararı
```

## Uyarı

Zelzele resmi bir kaynak değildir. Acil durumlarda AFAD'ın resmi duyurularını takip edin.
Hiçbir deprem tahmini yapmaz — deprem tahmini bilimsel olarak mümkün değildir.
