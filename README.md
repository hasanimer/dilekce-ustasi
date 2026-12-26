# Dilekçe Ustası

Türk hukukunda her tür dilekçeyi **kaynaklı ve doğrulanmış kurallarla** yazan ve denetleyen bir Claude skill'i.

Claude Code'a kurulduğunda bir dilekçe yazdırdığınızda ya da bir taslağı kontrol ettirdiğinizde kendiliğinden devreye girer. Kuralların dayanağı, her bulgusu birincil kaynaktan (mevzuat.gov.tr / Bedesten konsolide metinleri, Resmî Gazete, Yargıtay, Danıştay ve AYM karar metinleri, TDK Yazım Kılavuzu) ayrıca kontrol edilmiş bir araştırmadır. Bilgi tarihi: **30.11.2026**; kanun yolu süreleri ve parasal sınırlar **26.12.2026**'da yeniden kontrol edildi.

## Ne yapar?

- **Yazım:** Dilekçe türüne göre zorunlu unsurları, süreleri ve dava şartlarını kontrol eder. Vakıa, delil, norm ve talebi yazmadan önce eşleştirir. Uygun iskeleti seçip metni yazar, kullandığı künyeleri doğrular ve göndermeden önceki kontrol listesinden geçirir.
- **Denetim:** Mevcut bir taslağı inceler. Sorunları üç başlıkta raporlar: **kritik** (hak kaybı riski), **önemli** ve **iyileştirme**. Her bulguyu taslaktaki yere bağlar ve düzeltilmiş metni verir.
- **Soru:** "İstinaf sebebi nasıl yazılır?", "Süre ne kadar?" gibi sorulara kaynaklı ve kısa yanıt verir.

Kapsadığı dilekçeler: dava, cevap, replik/düplik, ıslah, bilirkişi raporuna itiraz, istinaf, temyiz, icra (takip talebi, ödeme emrine itiraz, şikâyet, itirazın iptali), ceza (KYOK itirazı, tutuklamaya itiraz, istinaf, temyiz), idari dava ve yürütmeyi durdurma, AYM bireysel başvuru ve AİHM başvurusu.

## İçerik

```
skills/dilekce-ustasi/
├── SKILL.md                      iş akışları, altın kurallar, atıf doğrulama protokolü
├── references/
│   ├── zorunlu-unsurlar.md       dilekçe türüne göre zorunlu unsur, süre, eksikliğin sonucu, yıllık parasal sınırlar
│   ├── ictihat-dersleri.md       dilekçe yüzünden kaybedilen davalar ve dersleri
│   ├── yapi-ve-yazim.md          yapı, eşleştirme tablosu, makam başlığı, olaylar, talep, delil, üslup, biçim, UYAP
│   ├── kontrol-listesi.md        göndermeden önce kontrol listesi
│   ├── imla-ve-noktalama.md      TDK'ya göre yazım ve noktalama (dilekçede en sık hatalar)
│   ├── arka-plan.md              hâkim beklentileri, ampirik bulgular, yabancı kurallar, yapay zekâ
│   └── kaynakca.md               kaynakça ve yöntem notu
└── evals/                        test senaryoları (claude plugin eval biçiminde)
```

## Kurulum

### Claude Code eklentisi olarak

Claude Code içinde:

```
/plugin marketplace add hasanimer/dilekce-ustasi
/plugin install dilekce-ustasi@dilekce-ustasi-market
```

### Elle

```
git clone https://github.com/hasanimer/dilekce-ustasi.git
```

Ardından `skills/dilekce-ustasi` klasörünü `~/.claude/skills/` altına kopyalayın.

### Claude.ai / Claude Desktop

`skills/dilekce-ustasi` klasörünü zip'leyip **Settings → Capabilities → Skills** bölümünden yükleyin.

## Kullanım örnekleri

- "Ekteki dava dilekçesini UYAP'tan vermeden önce kontrol eder misin?"
- "Kira tespit davasında istinaf dilekçesi yaz; gerekçeli karar 20.11.2026'da tebliğ edildi."
- "Ceza temyizinde ayrıntılı gerekçeyi sonra ek dilekçeyle verebilir miyim, süre ne kadar?"

Skill, Türk hukuku araştırma araçları (mevzuat ve içtihat MCP sunucuları) bağlıysa künyeleri ve güncel mevzuat metnini bu araçlarla doğrular. Araç yoksa doğrulayamadığı atıfları işaretler.

## Test sonuçları

Skill, sekiz senaryoda (dördü bilerek kurulmuş tuzak) aynı model ve araçlarla skill'siz çalışmayla karşılaştırıldı. Karşılaştırmayı, çıktının hangi yolla üretildiğini bilmeyen bağımsız bir değerlendirici yaptı:

- Skill 8 görevin 7'sinde daha iyi bulundu. Ortalama puanlar 10 üzerinden 8,6 ve 6,9.
- Skill'siz yanıtlar iki görevde, 7589 sayılı Kanunla kaldırılan belirsiz alacak davasını (HMK 107) önerdi. Bir görevde de tüketici hakem heyeti kararına itiraz süresini eski hâliyle (15 gün) verdi.

Bu karşılaştırma 1.0.0 sürümüyle yapıldı. 1.1.0 ile eklenen dokuzuncu senaryo (`temyiz-siniri-dava-tarihi`) ve yeni bölümler henüz karşılaştırmaya girmedi.

## Önemli uyarılar

- Bu skill bir **taslak ve denetim yardımcısıdır, hukuki tavsiye değildir.** Üretilen metnin hukuki sorumluluğu, son kontrolü ve imzası avukata aittir.
- Mevzuat sık değişir. Her dilekçe öncesinde ilgili hükmün güncel metnini ve kullanılacak her içtihadı resmî kaynaktan kontrol edin.
- Doğrulanamayan veya hesapla bulunan noktalar referans dosyalarında açıkça işaretlenmiştir. Örneğin 2027 mahkeme parasal sınırları yeniden değerleme oranıyla hesaplanmıştır; Adalet Bakanlığının 2027 tablosuyla teyit edilmelidir.
- Skill, dilekçeye yalnız kullanıcının verdiği bilgileri yazar. Taraf, vekil ve tutar gibi eksik bilgiler için yer tutucu bırakır.

## Lisans

[MIT](LICENSE)
