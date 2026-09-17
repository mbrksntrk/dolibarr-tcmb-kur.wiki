# Ayarlar

Kurulum → Modüller → TCMB Döviz Kurları → ⚙. Değişiklikler güvenlik denetim günlüğüne (eski → yeni) yazılır.

| Ayar | Varsayılan | Açıklama |
|---|---|---|
| Para birimleri | `USD,EUR,GBP` | ISO kodları, virgülle. Bültende olmayan kod atlanır ve günlükte görünür. |
| Kur türü | Döviz Alış | Döviz Alış / Döviz Satış / Efektif Alış / Efektif Satış / Alış-Satış Ortalaması |
| Kuru ertesi iş gününe yaz | açık | D tarihli bülten D+1 (hafta sonu atlanır) tarihiyle kaydedilir. Kapalı: bülten tarihiyle. |
| Çapraz kur | açık | Ana para birimi TRY değilse seçilen para birimleri + TRY için çapraz hesaplama. |
| Eksik para birimini otomatik ekle | açık | Dolibarr Çoklu Para Birimi listesinde yoksa tanımlar (adı `llx_c_currencies`'ten). |
| Aynı tarihte kur varsa yazma | açık | Kapalıysa aynı güne ikinci satır eklenir; Dolibarr en yeniyi kullanır. |
| Geçmişi doldur — varsayılan gün | 30 | Düğme ve MCP aracı varsayılanı (en fazla 400). |
| Tatilde geriye bakılacak gün | 10 | Belirli tarihin bülteni yoksa geriye bakış sınırı. |
| HTTP zaman aşımı | 20 sn | |
| Günlük saklama | 90 gün | `llx_tcmbkur_log` temizliği; 0 = silme. |

## Aynı sayfada

- **İşlemler:** *Son bülteni şimdi aktar*, *Geçmişi doldur (N gün)*, zamanlanmış görev bağlantısı.
- **Güncel TCMB bülteni:** tüm para birimleri; alış/satış/efektif değerleri, Dolibarr'a yazılacak kur, Dolibarr'daki son kayıt. Seçili olmayanlar soluk.
- **Çalışma günlüğü:** tarih, mod (sync/backfill/cron/mcp), bülten, kur tarihi, durum, yazılan/atlanan, ayrıntı.

## Dolibarr tarafında önerilen ayarlar

- Kurulum → Çoklu Para Birimi → **"Belge tarihine göre kur kullan"** (`MULTICURRENCY_USE_RATE_ON_DOCUMENT_DATE`) açık olsun; böylece geçmiş tarihli fatura o günün TCMB kurunu alır.
- Çekirdek "Tüm döviz kurlarını güncelle" görevini (ECB kaynaklı) kapatın.
