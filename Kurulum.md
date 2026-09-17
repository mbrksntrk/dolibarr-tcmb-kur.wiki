# Kurulum

1. `htdocs/custom/tcmbkur/` altına kopyalayın ya da [Releases](https://github.com/mbrksntrk/dolibarr-tcmb-kur/releases) ZIP'ini Kurulum → Modüller → **Harici modül yükle** ile kurun.
2. Çoklu Para Birimi modülü açık olsun; Kurulum → Modüller → **TCMB Döviz Kurları** → aktif edin.
3. Ayarlar (⚙): para birimleri, kur türü, tarih davranışı. **Geçmişi doldur** ile son 30 günü çekin.
4. Kurulum → Zamanlanmış görevler → *TcmbKurDailySync* saatini 16:00 sonrasına alın. Dolibarr'ın kendi "Tüm döviz kurlarını güncelle" görevini kapatın (ECB kaynaklı, TCMB ile çakışır).
5. Yetkiler: *TCMB kurlarını görüntüle* / *güncelle*.


## 0.2.x'ten yükseltme

Eski sürüm (yalnız USD/EUR) üzerine kurulabilir: modülü kapatıp açın; eski cron görevi silinir, yeni *TcmbKurDailySync* eklenir. Eski kur kayıtları korunur; "Geçmişi doldur" eksik günleri ve para birimlerini tamamlar.
