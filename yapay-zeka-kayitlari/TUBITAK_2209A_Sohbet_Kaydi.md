# TÜBİTAK 2209-A — Sohbet kaydı

> Bu kayıt kullanıcı mesajlarını aynen, asistan yanıtlarını ise metinsel özet olarak içerir. Görsel arayüz bileşenleri ve dosya önizlemeleri dahil değildir. İlk yanıttaki proje özeti ayrıca tam metin olarak aktarılmıştır.

## 1. Kullanıcı

# TÜBİTAK 2209-A Proje Hazırlama Süreci

## Prompt 1 — Proje konusunun belirlenmesi

Öğrenci evlerinde akıllı ev sistemleri ile enerji tasarrufu konusunu TÜBİTAK 2209-A formatına uygun bir araştırma önerisi olarak ele al. Proje başlığını ve kapsamını belirle. Proje gerçekleştirilmeyecek, yalnızca araştırma önerisi hazırlanacaktır.

## Prompt 2 — Problem ve gerekçe

Projenin araştırma problemini belirle ve önemini güvenilir kaynaklarla gerekçelendir.

## Prompt 3 — Literatür araştırması

Konuyla ilgili güncel ve güvenilir akademik kaynakları araştır. Kaynakların bağlantılarını ve projeyle ilişkilerini açıkla.

## Prompt 4 — Kaynak doğrulama

Önerdiğin kaynakların gerçekliğini, güvenilirliğini ve araştırmayla ilişkisini kontrol et. Doğrulanamayan kaynakları belirt.

## Prompt 5 — Amaç ve araştırma sorusu

Projenin amacını, araştırma sorusunu ve ölçülebilir hipotezini oluştur.

## Prompt 6 — Araştırma yöntemi

Projenin araştırma yöntemini, örneklemini, veri toplama sürecini ve veri analiz yöntemini belirle. Basit ve uygulanabilir bir yöntem öner.

## Prompt 7 — Beklenen sonuç ve katkı

Projenin beklenen sonuçlarını, özgün değerini ve bilimsel, toplumsal, ekonomik katkılarını açıkla. Gerçekleşmemiş sonuçlar üretme.

## Prompt 8 — Etik ve sorumlu yapay zekâ kullanımı

Projeyi gizlilik, kişisel veri, taraflılık, telif, akademik dürüstlük ve kaynak doğrulama açısından değerlendir.

## Prompt 9 — Eleştirel değerlendirme ve düzeltme

Hazırlanan proje önerisini TÜBİTAK 2209-A açısından değerlendir. Hataları, eksiklikleri ve tutarsızlıkları belirle, gerekçeli düzeltmeler öner.

## Prompt 10 — Nihai proje özeti ve sunumu

Onayladığımız düzeltmeleri dikkate alarak TÜBİTAK 2209-A düzeyinde tam 250 kelimelik, akademik ve sunuma hazır bir proje özeti yaz. Problem, amaç, özgün değer, yöntem, beklenen sonuç ve katkıları kapsasın. Ayrıca 5 anahtar kelime belirle. Özeti ve anahtar kelimeleri ayrı tut.

## Prompt 11 — Yapay zekâ kullanımının raporlanması

Proje hazırlama sürecindeki yapay zekâ kullanım amaçlarını, katkılarını, hatalarını ve öğrenci müdahalelerini şeffaf biçimde raporla. Yalnızca gerçekten gerçekleşen işlemleri belirt.

## Prompt 12 — Prompt kayıtlarının oluşturulması

Bu sohbet boyunca verdiğim tüm promptları değiştirmeden kronolojik sırayla bir Markdown (.md) dosyasına kaydet.


## Asistan — İlk araştırma önerisi

### Prompt 1 — Konu ve kapsam
Öğrenci Evlerinde Akıllı Ev Sistemleri Kullanılarak Elektrik Tüketiminin İzlenmesi ve Enerji Tasarrufu Potansiyelinin Araştırılması. Bilgisayar ve bilişim bilimleri; IoT, enerji yönetimi, veri analizi ve otomasyon. Akıllı prizler, tüketim arayüzü, zamanlama ve otomatik kapatma önerildi. Fiziksel uygulama yapılmayacak.

### Prompt 2 — Problem ve gerekçe
Cihaz bazında tüketim bilgisinin eksikliği ve gereksiz elektrik tüketimi araştırma problemi olarak belirlendi. Öğrenci evleri için düşük maliyetli çözümler hedeflendi.

### Prompt 3–4 — Literatür ve kaynak kontrolü
İlk yanıtta aşağıdaki yayınlar önerildi; yayın kayıtlarının kontrol edildiği, bazı tam metinlere erişilemediği belirtildi. Bu dışa aktarımda kaynaklar yeniden doğrulanmadı.

- Boomsma, Vringer ve Van Soest (2025): https://doi.org/10.1016/j.jeem.2025.103163
- A Review of Residential Energy Feedback Studies (2023): https://www.sciencedirect.com/science/article/pii/S0378778823003018
- Mobil ve web arayüzleri sistematik derlemesi (2020): https://doi.org/10.1016/j.rser.2020.110187
- Akıllı ev enerji yönetimi meta-derlemesi (2020): https://bies.lbl.gov/publications/impacts-agents-and-functions
- Zangheri, Serrenho ve Bertoldi (2019): https://doi.org/10.3390/en12193788

### Prompt 5 — Amaç ve hipotez
Akıllı ev izleme ve kontrol sistemlerinin izlenen cihazların günlük elektrik tüketimini azaltıp azaltmadığı araştırılacaktır. H0: anlamlı farklılık yoktur. H1: tüketim anlamlı düzeyde azalır. Bağımlı değişken günlük kWh tüketimidir.

### Prompt 6 — Yöntem
20 gönüllü öğrenci evi, 10 deney ve 10 kontrol evi; 14 gün başlangıç ölçümü ve 14 gün müdahale. Deney grubunda geri bildirim ve güvenli cihazlarda otomasyon, kontrol grubunda yalnızca ölçüm. Python, SQLite ve web arayüzü önerildi. Ev bazında tüketim değişimleri karşılaştırılacak; uygun olduğunda bağımsız örneklem t-testi kullanılacak. Tasarruf oranı = (önceki tüketim − sonraki tüketim) / önceki tüketim × 100. Örneklem güç analiziyle doğrulanmadı. 12 haftalık varsayımsal takvim ve bağlantı kesintisi, eksik veri, katılımcı kaybı, cihaz güvenliği riskleri ele alındı.

### Prompt 7 — Beklenen katkı
Enerji farkındalığı, gereksiz tüketimin belirlenmesi, ekonomik ve çevresel katkı beklentileri açıklandı. Kesin tasarruf oranı veya deney sonucu verilmedi.

### Prompt 8 — Etik
Gönüllü onam, kodlama, veri güvenliği, taraflılık, telif, akademik dürüstlük ve yapay zekâ şeffaflığı ele alındı.

### Prompt 9 — Eleştirel değerlendirme
Kapsamın izlenen cihazlarla sınırlandırılması, pilot çalışma olarak tanımlanması, kontrol grubu, akıllı prizlerin kendi tüketimi ve kurulum maliyetinin hesaba katılması önerildi. Öğrencinin ayrıca onay vermediği belirtildi.

### Prompt 10 — Proje özeti (tam metin)
TÜBİTAK 2209-A ARAŞTIRMA PROJESİ ÖNERİSİ

Öğrenci Evlerinde Akıllı Ev Sistemleri Kullanılarak Elektrik Tüketiminin İzlenmesi ve Enerji Tasarrufu Potansiyelinin Araştırılması

Özet

Üniversite öğrencilerinin yaşadığı evlerde elektrikli cihazların gereksiz kullanımı ve tüketim bilgilerinin yeterince izlenmemesi, enerji verimliliği açısından araştırılması gereken bir problem oluşturmaktadır. Bu araştırma, nesnelerin interneti tabanlı akıllı ev sistemlerinin öğrenci evlerindeki elektrik tüketimine etkisini incelemeyi amaçlamaktadır. Projenin özgün değeri, öğrenci evlerinin ekonomik koşullarına uygun, düşük maliyetli tüketim izleme ve otomasyon bileşenlerinin bütünleşik bir araştırma modeli içerisinde değerlendirilmesidir.

Araştırmada kontrol gruplu, ön test ve son test ölçümlerine dayanan bir pilot çalışma tasarlanmıştır. Önerilen örneklem, deney ve kontrol gruplarına ayrılacak yirmi gönüllü öğrenci evinden oluşmaktadır. İlk on dört günlük dönemde her iki grubun seçilen elektrikli cihazlarının tüketimi akıllı prizler aracılığıyla ölçülecektir. Sonraki on dört günlük dönemde deney grubunda tüketim geri bildirimi ve güvenli cihazlara yönelik zamanlama özellikleri etkinleştirilecek, kontrol grubunda ise yalnızca ölçüm sürdürülecektir. Elde edilmesi planlanan veriler bir veri tabanında saklanacak ve yazılım arayüzü üzerinden görselleştirilecektir. Grupların günlük ortalama elektrik tüketimindeki değişimler karşılaştırılarak tasarruf potansiyeli değerlendirilecektir. İstatistiksel analiz yönteminin veri dağılımına uygun olarak seçilmesi planlanmaktadır.

Araştırmanın, gereksiz elektrik tüketiminin belirlenmesine, öğrencilerin enerji farkındalığının geliştirilmesine ve ekonomik açıdan erişilebilir akıllı ev çözümlerinin değerlendirilmesine katkı sağlaması beklenmektedir. Önerilen sistemin kullanım maliyetleri ve kendi elektrik tüketimi de ekonomik değerlendirmede dikkate alınacaktır. Katılımcı gizliliğinin korunması, gönüllü katılımın sağlanması ve kişisel verilerin güvenli biçimde saklanması araştırmanın temel etik ilkeleridir. Çalışmanın bilgisayar ve bilişim bilimleri açısından veri toplama, otomasyon ve enerji yönetimi uygulamalarına yönelik örnek bir araştırma yaklaşımı sunması hedeflenmektedir. Olası araştırma bulgularının gelecekte benzer öğrenci konutlarına yönelik bilimsel çalışmalar için yol gösterici olması öngörülmektedir. Bu çalışma yalnızca araştırma önerisi niteliğinde olup herhangi bir deneysel sonuç içermemektedir.

Anahtar kelimeler: Akıllı ev sistemleri, nesnelerin interneti, enerji tasarrufu, öğrenci evleri, enerji yönetimi.

### Prompt 11 — Yapay zekâ kullanımı
ChatGPT (GPT-6.2) konu, literatür, yöntem, etik, eleştirel değerlendirme ve özet hazırlamada kullanıldı. Öğrenci konu ve koşulları belirledi; örneklem, süre ve teknoloji seçimleri asistan önerisiydi. Tam metin erişimi, güç analizi, maliyet ve özgünlük doğrulaması sınırlılıkları belirtildi. Deney gerçekleştirilmedi.

### Prompt 12 — Kayıt
TUBITAK_2209A_Prompt_Kayitlari.md oluşturuldu.

## 2. Kullanıcı

Oluşturulan 250 kelimelik raporu ms word olarak bu projeyede göster

### Asistan
250 kelimelik özet, başlık ve beş anahtar kelime ile tek sayfalık Word belgesi hazırlandı. Times New Roman 12 punto, 1,15 satır aralığı, A4, iki yana yaslı metin seçildi. Resmî formun birebir kopyası olmadığı belirtildi.

Dosya: TUBITAK_2209A_Proje_Ozeti.docx

## 3. Kullanıcı

tubitak 2209-A formatına uygun raporu hazırla

### Asistan
Altı sayfalık Word araştırma önerisi hazırlandı. Genel bilgiler, 250 kelimelik özet, bilimsel nitelik, amaç, yöntem, çalışma takvimi, risk yönetimi, araştırma olanakları, yaygın etki, bütçe, etik, yapay zekâ beyanı ve kaynakça eklendi. Literatür taraması ve rapor yazımı ayrı iş paketleri olmaktan çıkarıldı. Kurum ve danışman bilgileri boş bırakıldı; bütçe ve olanakların doğrulanmadığı belirtildi. TYBS üzerinden oluşturulan resmî form yerine ders ödevi taslağı olduğu açıklandı.

Dosya: TUBITAK_2209A_Arastirma_Onerisi.docx

## 4. Kullanıcı

docs yerine formatını pdf olucak sekilde değiştir

### Asistan
Altı sayfalık rapor içerik ve düzen korunarak PDF formatına dönüştürüldü.

Dosya: TUBITAK_2209A_Arastirma_Onerisi.pdf

## 5. Kullanıcı

kaynakça ve giriş kısmı ayrı olsun isimleri ve projeyi yazdığımız yer kapak şeklinde ayrı olsun aynı şekilde kaynakça ve projenin hazırlanmasında yardımcı olunan yapay zekalar kısmı ayrı olsun

### Asistan
Rapor dokuz sayfa olarak yeniden düzenlendi: 1. Kapak; 2. Özet; 3. Giriş; 4. Bilimsel nitelik, özgün değer, amaç ve hedefler; 5. Yöntem; 6. Proje yönetimi, takvim ve riskler; 7. Yaygın etki, etik, bütçe ve ekler; 8. Kaynakça; 9. Projenin hazırlanmasında yararlanılan yapay zekâ. Kapaktaki kişisel bilgiler boş bırakıldı.

Dosya: TUBITAK_2209A_Duzenlenmis_Rapor.pdf

## 6. Kullanıcı

docx formatındada paylaş

### Asistan
Dokuz sayfalık düzenlenmiş rapor Word formatında paylaşıldı. PDF ile aynı içerik ve sayfa düzenine sahip olduğu belirtildi.

Dosya: TUBITAK_2209A_Duzenlenmis_Rapor.docx

## 7. Kullanıcı

bu sohbetin .md versiyonunu hazırla

### Asistan
Bu Markdown sohbet kaydı hazırlandı.

## 8. Kullanıcı

markdownda tarih saat gibi bilgiler bulunmasın

### Asistan
Sohbet kaydından tarih ve saat bilgileri kaldırıldı. Akademik kaynakların yayın yılları ve araştırma süreleri korundu.
