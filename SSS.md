# Sık Sorulan Sorular

**Bugünün kuru neden yarının tarihiyle yazıldı?**
Tasarım gereği: TCMB'nin D tarihli bülteni D+1 günündeki işlemlerde kullanılır (VUK 280). Bülten tarihiyle yazılmasını isterseniz ayardan "Kuru ertesi iş gününe yaz" seçeneğini kapatın.

**Faturada kur otomatik gelmiyor.**
Dolibarr Çoklu Para Birimi ayarlarında "Belge tarihine göre kur kullan" açık olmalı; ayrıca faturanın para birimi modülün seçili para birimlerinde olmalı.

**Cuma bülteni Pazartesi'ye yazıldı, Cumartesi/Pazar için kur yok.**
Hafta sonu işlem günü değildir; Dolibarr en son kuru (Cuma bülteni → Pazartesi tarihli) kullanır. Belge tarihine göre kur açıkken Cumartesi tarihli belge Cuma bültenini alır.

**Tatil günü çalışan cron hata verir mi?**
Hayır: `today.xml` her zaman son yayınlanan bülteni döndürür; aynı tarih zaten kayıtlıysa "atlandı" olarak loglanır.

**Efektif kur ne zaman kullanılır?**
Nakit döviz işlemlerinde. Muhasebe değerlemesi için Döviz Alış varsayılandır.

**Şirket para birimimiz EUR, TRY işlemleri de var.**
"Çapraz kur" açıkken modül seçilen para birimlerini ve TRY'yi EUR bazında hesaplar (TRY/EUR ve TRY/USD üzerinden).

**Dolibarr'ın kendi "döviz kurlarını güncelle" görevi ile çakışır mı?**
Evet, o görev ECB kurlarını yazar; TCMB kullanıyorsanız onu kapatın.

**Eski 0.2.0 sürümünden geçtim, eski kurlar ne olacak?**
Korunur. "Geçmişi doldur" eksik gün/para birimlerini tamamlar; aynı tarihte kayıt varsa üzerine yazmaz.
