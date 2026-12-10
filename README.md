# Türkiye sıfır araç fiyatları (haftalık)

Türkiye'de satılan **sıfır otomobil ve hafif ticari araçların** versiyon bazında liste fiyatları, kampanyalı fiyatları ve ÖTV oranları.
Veriler markaların **resmi fiyat listelerinden** [Araba Vakti](https://arabavakti.com) tarafından günde iki kez okunur; bu depoya her pazartesi
o günkü tam liste eklenir. Aylık zam ve indirim özeti için: [aylık fiyat raporu](https://arabavakti.com/fiyat-raporu).

*Weekly list prices, campaign prices and special consumption tax (ÖTV) rates of every new car and light commercial vehicle version sold in
Turkey, read from the brands' official price lists by [Araba Vakti](https://arabavakti.com). English column names; prices in Turkish lira.*

## Dosyalar

| Dosya | İçerik |
|---|---|
| `veri/fiyat-listesi-guncel.csv` | En son haftanın listesi |
| `veri/fiyat-listesi-tum-haftalar.csv` | Bütün haftalar tek dosyada (zaman serisi için) |
| `veri/haftalik/fiyat-listesi-YYYY-AA-GG.csv` | Her haftanın ayrı kopyası |

Canlı (her an güncel) sürüm: <https://arabavakti.com/veri/fiyat-listesi.csv>

## Sütunlar

CSV: virgül ayraç, nokta ondalık, UTF-8, ilk satır başlık.

| Sütun | Açıklama |
|---|---|
| `date` | Verinin alındığı gün (İstanbul saati, YYYY-MM-DD) |
| `brand`, `model` | Marka ve model |
| `class` | Sınıf: `SEHIR` (A/B), `KOMPAKT` (C), `SEDAN` (D/E), `SUV`, `PREMIUM`, `SPOR`, `ELEKTRIKLI`, `TICARI` |
| `body_type` | Gövde: `HATCHBACK`, `SEDAN`, `SUV`, `CROSSOVER`, `STATION_WAGON`, `COUPE`, `CABRIO`, `MPV`, `PICKUP`, `VAN` |
| `version`, `trim`, `engine` | Markanın fiyat listesindeki versiyon adı, donanım paketi ve motor |
| `fuel` | `PETROL`, `DIESEL`, `HYBRID`, `PLUGIN_HYBRID`, `ELECTRIC`, `LPG` |
| `transmission` | `MANUAL`, `AUTOMATIC`, `DCT`, `CVT`, `SINGLE_SPEED` |
| `drivetrain` | `FWD`, `RWD`, `AWD` (biliniyorsa) |
| `model_year` | Model yılı |
| `power_hp`, `engine_cc`, `battery_kwh` | Güç (HP/PS; hibritte sistem gücü), silindir hacmi, batarya kapasitesi |
| `wltp_consumption` | WLTP karma tüketim, L/100 km (markanın yayımladığı) |
| `otv_rate` | Fiyat listesindeki ÖTV oranı (%) |
| `list_price_try` | Tavsiye edilen anahtar teslim liste fiyatı, TL |
| `campaign_price_try` | Varsa herkese açık kampanyalı fiyat, TL (liste fiyatından düşükse) |
| `url` | Versiyonun Araba Vakti sayfası (teknik özellikler, fiyat geçmişi, kaynak) |

Boş hücre: marka o bilgiyi yayımlamamış. Sütun eklenebilir; mevcut sütunların adı ve anlamı değişmez.

## Kaynak ve yöntem

- Fiyatlar her markanın resmi fiyat listesi sayfasından/dosyasından otomatik okunur; her versiyonun kaynağı `url` sütunundaki sayfada gösterilir.
- Fiyatlar markaların tavsiye ettiği satış fiyatlarıdır; bayide farklılık gösterebilir. Tüzel, filo, ÖTV muaf gibi özel fiyatlar dahil değildir.
- Marka fiyat listesini güncellerken (genelde ay başı) birkaç gün eski liste görünebilir.
- Hata görürseniz: info@arabavakti.com ya da bu depoda bir issue açın.

## Lisans ve atıf

Veri **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.tr)** lisanslıdır: ticari kullanım dahil serbestçe kullanabilir,
paylaşabilir ve değiştirebilirsiniz; **kaynak göstermeniz** yeterli. Önerilen atıf:

> Kaynak: Araba Vakti, markaların resmi fiyat listeleri (arabavakti.com)

Web sayfasında kullanıyorsanız lütfen kaynağı `https://arabavakti.com` adresine bağlantı olarak verin.
