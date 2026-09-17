# MCP Araçları (Dolibarr 24 AI modülü)

| Araç | Ne yapar |
|---|---|
| `tcmb_rates` | Bir tarihin bülteni: alış/satış/efektif kurlar, Dolibarr'a yazılacak değer, Dolibarr'daki son kayıt (salt okunur) |
| `tcmb_sync` | Son (ya da belirli tarihli) bülteni Dolibarr'a yaz; `backfill_days` ile geçmişi doldur |


Örnekler: "Bugünkü USD alış kuru?", "15 Eylül EUR kuru neydi?", "Son 30 günün kurlarını Dolibarr'a yaz."

`addMcpTools` hook'u ile kaydolur; araçlar MCP kullanıcısının modül yetkileriyle (*görüntüle* / *güncelle*) çalışır, `tcmb_sync` öncesi asistan onay ister.
