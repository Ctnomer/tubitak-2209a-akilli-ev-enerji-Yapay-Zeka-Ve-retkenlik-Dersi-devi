# Öğrenci Evlerinde Akıllı Ev Sistemleri ile Enerji Tasarrufu

**TÜBİTAK 2209-A formatında araştırma önerisi — Yapay Zekâ ve Verimlilik dersi ödevi**

Öğrenci Evlerinde Akıllı Ev Sistemleri Kullanılarak Elektrik Tüketiminin İzlenmesi ve Enerji Tasarrufu Potansiyelinin Araştırılması

> Bu depo yalnızca bir **araştırma önerisi** içerir. Proje fiilen yürütülmemiş, donanım kurulmamış ve katılımcılardan veri toplanmamıştır. Belgelerde deney sonucu yoktur. Bu bir TÜBİTAK başvurusu veya destek onayı değildir.

## Özet

Öğrenci evlerinde elektrikli cihazların gereksiz kullanımı ve tüketimin cihaz düzeyinde izlenmemesi, bu araştırmanın problemini oluşturur. Öneri, IoT tabanlı akıllı prizlerle tüketim izleme, geri bildirim ve güvenli zamanlama özelliklerinin seçili cihazların elektrik tüketimine etkisini incelemeyi amaçlar.

- **Tasarım:** Kontrol gruplu ön test–son test pilot çalışma (10 deney, 10 kontrol evi)
- **Süre:** 14 gün başlangıç ölçümü + 14 gün müdahale; toplam 12 haftalık plan
- **Sistem:** Akıllı priz → yerel ağ → Python → SQLite → web arayüzü ve zamanlama kuralları
- **Analiz:** Ev başına tüketim değişimi; tek yönlü Welch t-testi, gerekirse permütasyon testi
- **Etik:** KVKK'ya uygun onam, kodlanmış ev verisi, ham kayıtların paylaşılmaması

**Anahtar kelimeler:** Akıllı ev sistemleri, nesnelerin interneti, enerji tasarrufu, öğrenci evleri, enerji yönetimi

## Klasörler

| Klasör | İçerik |
|---|---|
| [`rapor/`](rapor/) | Araştırma önerisinin tam metni (PDF ve Word) |
| [`sunum/`](sunum/) | Proje sunumu (PDF ve PowerPoint) |
| [`oz-degerlendirme/`](oz-degerlendirme/) | Yapay zekâ kullanımına ilişkin kısa öz değerlendirme (PDF ve Word) |
| [`yapay-zeka-kayitlari/`](yapay-zeka-kayitlari/) | Hazırlık sürecindeki promptlar ve yapay zekâ ile yapılan sohbetin kaydı |

## Yapay zekâ kullanımı

Proje hazırlanırken ChatGPT (OpenAI) ve Claude (Anthropic) kullanılmıştır. Yapay zekâ çıktıları proje ekibi tarafından okunup değerlendirilmiş, değişiklikler yapay zekâ ile tekrar kontrol edilmiştir. Kaynaklar yayıncı, üniversite deposu ve DOI kayıtları üzerinden doğrulanmıştır. Ayrıntılar raporun "Projenin Hazırlanmasında Yararlanılan Yapay Zekâ" bölümünde ve `yapay-zeka-kayitlari/` klasöründedir.
