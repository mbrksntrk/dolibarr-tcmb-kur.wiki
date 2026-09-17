# Nasıl Çalışır

## Kaynak

- Güncel bülten: `https://www.tcmb.gov.tr/kurlar/today.xml`
- Arşiv: `https://www.tcmb.gov.tr/kurlar/YYYYMM/DDMMYYYY.xml` (iş günleri; tatil/hafta sonunda 404)
- Her para birimi için `Unit` (JPY, ISK gibi 100'lük), `ForexBuying/Selling`, `BanknoteBuying/Selling`. Modül tüm değerleri **birim başına** indirger.

## Tarih mantığı

TCMB bülteni iş günü ~15:30'da yayınlanır ve "D tarihli gösterge kurları"dır. VUK 280 ve GİB uygulamasında bir günün işlemleri **bir önceki iş gününün** bülteniyle değerlenir. Bu yüzden varsayılan davranış: D tarihli bülten → Dolibarr'a **D+1 iş günü** tarihiyle yazılır (Cuma bülteni → Pazartesi). "Kuru ertesi iş gününe yaz" kapatılırsa bülten tarihi kullanılır.

`MULTICURRENCY_USE_RATE_ON_DOCUMENT_DATE` açıkken Dolibarr, belge tarihine eşit ya da ondan önceki en yeni kuru seçer; böylece 16 Eylül tarihli fatura 15 Eylül bülteninin kurunu alır.

## Dolibarr kur yönü

| Alan | Anlamı | TRY ana birim, USD için |
|---|---|---|
| `rate` | 1 ana para birimi = X yabancı | 1 TRY = 0,0206 USD |
| `rate_direct` | 1 yabancı = X ana para | 1 USD = 48,59 TRY |

Ana para birimi TRY değilse (ör. EUR): USD için `rate = TRY/EUR ÷ TRY/USD`, TRY için `rate = TRY/EUR`.

## Tatil ve eksik günler

- Belirli bir tarih istenip bülten yoksa (tatil) en fazla *Tatilde geriye bakılacak gün* kadar geriye gidilir.
- "Geçmişi doldur" pencere içindeki her iş gününün kendi bültenini çeker; bülten yoksa o gün atlanır (sonraki iş günü zaten bir önceki bülteni taşır).
- Aynı tarihe ikinci kayıt yazılmaz (ayar).

## Yazma

Kurlar Dolibarr çekirdeğinin `CurrencyRate::create()` yöntemiyle (tetikleyiciler dahil) yazılır; `llx_multicurrency*` tablolarına doğrudan SQL yoktur. Eksik para birimi `MultiCurrency::create()` ile açılır.
