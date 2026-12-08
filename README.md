# TIA Portal — Kimya Tesisi Otomasyonu Uygulaması

Bu proje, **Siemens TIA Portal (LAD)** kullanılarak geliştirilmiş bir kimya tesisi batch (parti) otomasyon uygulamasıdır. Üç ısıtma kazanının doldurulması, belirlenen sürelerde ısıtılması, ana havuza boşaltılması ve karıştırıcı ile karıştırılması senaryosunu kapsar.

## Kullanılan Teknolojiler ve Yaklaşım
- **PLC / Yazılım:** Siemens TIA Portal (LAD)
- **Programlama Yapısı:** Modüler blok kurgusu (`OB1`, `FB`, Instance `DB`, süre `DB`)
- **Öne Çıkan Mantık:** Çoklu kazan için tek `FB` (`KAZANLAR`) kullanımı ve Data Block üzerinden süre parametrelendirme

---

## Proses ve Tesis Yapısı

Tesiste üç ayrı ısıtma kazanına sıvı hammadde doldurulur, kazanlar dolduğunda ilgili doldurma vanası kapatılıp ısıtma başlatılır; ısıtma süresi tamamlanınca boşaltma vanaları açılarak sıvılar ana havuza aktarılır ve ana havuzdaki karıştırıcı belirlenen süre boyunca çalıştırılır.

- **Proses Şeması:** ![Kimya Tesisi Proses Şeması](https://github.com/FurkanCsk/Kimya-Tesisi-Otomasyonu-Yapisal-Programlama/blob/main/Otomasyon%20Amaci.png)

---

## Blok ve Network Bazlı Çalışma Açıklamaları

### 1. Ana Program Blokları (`Main [OB1]`)

#### Network 1 — 1 Nolu Kazan Çalışma
- **Açıklama:** `%FB1` (`"KAZANLAR"`) bloğunu `%DB2` (`"Kazan 1"`) instance veri bloğu ile çağırır; `%I0.0` (`"Start But"`), `%I0.1` (`"Üst Seviye Sensörü 1"`), `%I0.4` (`"Alt Seviye Sensörü 1"`) ve `"Isıtma ve Karıştırma Süreleri"."Kazan 1 Isıtma Süresi"` girişlerini bağlayarak `%Q0.0` (`"Doldurma Vanası 1"`), `%Q0.3` (`"Boşaltma Vanası 1"`) ve `%Q0.6` (`"Isıtıcı 1"`) çıkışlarını yönetir.
- **Görsel:** 

![Main OB1 - Network 1](https://github.com/FurkanCsk/Kimya-Tesisi-Otomasyonu-Yapisal-Programlama/blob/main/main1.png)

#### Network 2 — 2 Nolu Kazan Çalışma
- **Açıklama:** `%FB1` (`"KAZANLAR"`) bloğunu `%DB3` (`"Kazan 2"`) instance veri bloğu ile çağırır; 2. kazan sensörleri (`%I0.2`, `%I0.5`) ve ısıtma süresi parametresiyle `%Q0.1` (`"Doldurma Vanası 2"`), `%Q0.4` (`"Boşaltma Vanası 2"`) ve `%Q0.7` (`"Isıtıcı 2"`) çıkışlarını sürer.
- **Görsel:** 

![Main OB1 - Network 2](https://github.com/FurkanCsk/Kimya-Tesisi-Otomasyonu-Yapisal-Programlama/blob/main/main2.png)

#### Network 3 — 3 Nolu Kazan Çalışma
- **Açıklama:** `%FB1` (`"KAZANLAR"`) bloğunu `%DB4` (`"Kazan 3"`) instance veri bloğu ile çağırır; 3. kazan sensörleri (`%I0.3`, `%I0.6`) ve ısıtma süresi parametresiyle `%Q0.2` (`"Doldurma Vanası 3"`), `%Q0.5` (`"Boşaltma Vanası 3"`) ve `%Q1.0` (`"Isıtıcı 3"`) çıkışlarını kontrol eder.
- **Görsel:** 

![Main OB1 - Network 3](https://github.com/FurkanCsk/Kimya-Tesisi-Otomasyonu-Yapisal-Programlama/blob/main/main3.png)

#### Network 4 — Kazanların Dolduğunu Anlama
- **Açıklama:** `%I0.1`, `%I0.2` ve `%I0.3` üst seviye sensörlerinin tamamı aktif olduğunda `%M10.0` (`"Kazan Doldu Mem"`) hafıza bitini `SET` eder.
- **Görsel:** 

![Main OB1 - Network 4](https://github.com/FurkanCsk/Kimya-Tesisi-Otomasyonu-Yapisal-Programlama/blob/main/main4.png)

#### Network 5 — Kazanların Hepsi Boşaldığında Karıştırıcıyı Çalıştırma-1
- **Açıklama:** `%I0.4`, `%I0.5`, `%I0.6` alt seviye sensörleri ve `%M10.0` (`"Kazan Doldu Mem"`) sağlandığında `%DB5` (`"Timer 2"`, `TP`) darbe zamanlayıcısını `"Isıtma ve Karıştırma Süreleri"."Karıştırma Süresi"` değeriyle başlatır.
- **Görsel:** 

![Main OB1 - Network 5](https://github.com/FurkanCsk/Kimya-Tesisi-Otomasyonu-Yapisal-Programlama/blob/main/main5.png)

#### Network 6 — Kazanların Hepsi Boşaldığında Karıştırıcıyı Çalıştırma-2
- **Açıklama:** `"Timer 2".Q` aktif olduğunda `%Q1.1` (`"Karıştırıcı"`) çıkışını çalıştırır ve `%M10.0` (`"Kazan Doldu Mem"`) hafıza bitini `RESET` eder.
- **Görsel:** 

![Main OB1 - Network 6](https://github.com/FurkanCsk/Kimya-Tesisi-Otomasyonu-Yapisal-Programlama/blob/main/main6.png)

---

### 2. Kazan Kontrol Fonksiyon Bloğu (`KAZANLAR [FB1]`)

#### Network 1 — Kazanı Doldurma
- **Açıklama:** `#Start` aktif ve `#"Kazan Dolu"` pasifken `#"Merker 1"` (`SR`) set edilerek `#"Kazanı Doldur"` çıkışı aktiflenir; `#"Kazan Dolu"` geldiğinde `R1` ile doldurma durdurulur.
- **Görsel:** 

![FB1 - Network 1](https://github.com/FurkanCsk/Kimya-Tesisi-Otomasyonu-Yapisal-Programlama/blob/main/Kazanlar1.png)

#### Network 2 — Isıtma Süresi
- **Açıklama:** `#"Kazan Dolu"` aktif olduğunda `#"Timer 1"` (`TON`) zamanlayıcısı `PT = #"Isıtma Süresi"` boyunca sayar.
- **Görsel:** 

![FB1 - Network 2](https://github.com/FurkanCsk/Kimya-Tesisi-Otomasyonu-Yapisal-Programlama/blob/main/Kazanlar2.png)

#### Network 3 — Isıtıcıyı Çalıştır
- **Açıklama:** `#"Kazan Dolu"` aktifken `#"Merker 2"` (`SR`) ile `#"Isıtıcıyı Çalıştır"` çıkışı devreye alınır; `#"Timer 1".Q` süresi dolduğunda `R1` ile ısıtıcı kapatılır.
- **Görsel:** 

![FB1 - Network 3](https://github.com/FurkanCsk/Kimya-Tesisi-Otomasyonu-Yapisal-Programlama/blob/main/Kazanlar3.png)

#### Network 4 — Kazanı Boşaltma
- **Açıklama:** `"Timer 1".Q` aktif olduğunda `#"Merker 3"` (`SR`) set edilerek `#"Kazanı Boşalt"` çıkışı açılır; `#"Kazan Boş"` sinyali geldiğinde `R1` ile boşaltma kapatılır.
- **Görsel:** 

![FB1 - Network 4](https://github.com/FurkanCsk/Kimya-Tesisi-Otomasyonu-Yapisal-Programlama/blob/main/Kazanlar4.png)

---

## Çalıştırma ve Test Adımları
1. TIA Portal projesini açın ve `OB1`, `FB1`, instance DB'ler ile süre Data Block yapılandırmasını kontrol edin.
2. `"Isıtma ve Karıştırma Süreleri"` veri bloğunda kazan ısıtma sürelerini ve ana havuz karıştırma süresini tanımlayın.
3. Programı derleyin (**Compile**) ve **PLCSIM** (veya uygun PLC) üzerine yükleyin.
4. Start butonu (`%I0.0`) ile doldurma, üst seviye algılama, ısıtma, boşaltma ve karıştırıcı adımlarını test edin.
