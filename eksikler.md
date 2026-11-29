# Avionics Flight Computer PCB — Hatalar ve Eksikler

**İnceleme tarihi:** 2026-11-26
**İncelenen dosyalar:** `Avionics_Flight_Computer_PCB.kicad_sch`, `Avionics_Flight_Computer_PCB.kicad_pcb`, `Avionics_Flight_Computer_PCB.kicad_pro`, `Avionics_Flight_Computer_gerber.zip`, `README.md`

> **Güncelleme — 2026-11-26 (KiCad 10.0.8)**
> - Kritik maddeler 1–3 şemada ve PCB'de düzeltildi (ayrıntılar aşağıda).
> - ERC: 0 ihlal. DRC (şema eşleşme kontrolü dahil): 0 ihlal, 0 bağlanmamış öğe, 0 parity hatası.
> - PDF, gerber/drill zip'i ve `pcb_top/bottom/angle.png` görselleri yeniden üretildi.
> - Değişiklik öncesi dosyalar `_yedek_orijinal_2026-11-26\` klasöründe.

> **Yöntem ve sınırlar**
> - İlk incelemede bilgisayardaki `kicad-cli` 9.0.7, proje dosyaları ise KiCad 10 formatında olduğu için ERC/DRC çalıştırılamadı; bulgular şema ve PCB dosyalarının doğrudan ayrıştırılmasıyla elde edildi. Düzeltmeler KiCad 10.0.8 ile doğrulandı.
> - Verilen mesafeler pad merkezleri arasındaki düz mesafedir, iz uzunluğu değildir. "Toplam iz" geçen yerler iz uzunluğudur.
> - BNO055 datasheet PDF'i okunamadı. BNO055 pin önerileri Bosch uygulama notu ve referans tasarımlardan alındı; datasheet ile teyit edilmeli.
> - "(README)" işareti, maddenin README'deki *Known Limitations* bölümünde kısmen yer aldığını gösterir.

## Özet

| # | Öncelik | Konu | README'de | Durum |
|---|---|---|---|---|
| 1 | Kritik | BNO055 SDA/SCL ters bağlı | — | ✅ Düzeltildi |
| 2 | Kritik | J3 pin sırası E220 ile uyumsuz | Kısmen | ✅ Düzeltildi |
| 3 | Kritik | E220 (1 W) 3.3 V'luk ince hattan besleniyor | Kısmen | ✅ Düzeltildi |
| 4 | Önemli | BNO055 yapılandırma pinleri ve dekuplajı | Kısmen | ✅ Düzeltildi |
| 5 | Önemli | MCU dekuplajı (VCAP_2, VDD_50/75/100) | Kısmen | ✅ Çözüldü |
| 6 | Önemli | HSE kristal yerleşimi | — | ✅ Düzeltildi |
| 7 | Önemli | NRST, SWD ve BOOT0 | — | ✅ Düzeltildi |
| 8 | Önemli | LM2596 buck yerleşimi | — | ✅ Düzeltildi |
| 9 | Önemli | Parçalı GND dökümü | — | ✅ Düzeltildi |
| 10 | Önemli | Güç izi genişlikleri ve netclass | — | ✅ Düzeltildi |
| 11 | Önemli | Sensör ve analog besleme gürültüsü | — | ✅ Düzeltildi |
| 12–18 | Küçük | BOM, üretim dosyaları, silkscreen, DRC ayarları | Kısmen | ✅ Düzeltildi |
| 19–22 | İşlevsel | Pyro çıkışı, kayıt, batarya ölçümü, arayüz ve güç | — | ✅ Düzeltildi |
| 23 | İşlevsel | Mekanik dayanım | — | ✅ Düzeltildi |

---

## Kritik — ✅ düzeltildi (2026-11-26)

> **Sorun** satırları düzeltme öncesi durumu anlatır; yapılan değişiklik **Düzeltme** satırlarındadır.

### 1. BNO055 SDA/SCL ters bağlı — ✅ Düzeltildi
- **Konum:** U3 (BNO055) pin 19 ve pin 20.
- **Sorun:** I2C modunda pin 20 (COM0) SDA, pin 19 (COM1) SCL'dir. Tasarımda pin 20 `/I2C1_SCL` hattına (U2 PB6, pin 92), pin 19 ise `/I2C1_SDA` hattına (U2 PB7, pin 93) bağlı. MS5611 (U4) doğru bağlı. Bu haliyle BNO055 I2C üzerinden yanıt vermez.
- **Düzeltme:**
  - Şema: U3 pin 19 → `/I2C1_SCL`, pin 20 → `/I2C1_SDA`.
  - PCB: U3–U4 arasındaki iki izin hatları değiştirildi. MS5611 (U4) girişinde kısa bir çaprazlamayla U4 pin 8 SCL'ye, pin 7 SDA'ya yeniden bağlandı. Özdeş pull-up dirençleri R2 ve R3'ün yerleri değiştirildi; her biri şemadaki hattında kaldı.

### 2. J3 pin sırası E220-400T30D ile uyumsuz — ✅ Düzeltildi
- **Konum:** J3 (1x06 pin başlığı).
- **Sorun:**
  - J3: 1 GND, 2 GND, 3 UART3_TX (PB10), 4 UART3_RX (PB11), 5 3V3, 6 GND.
  - E220-400T30D: 1 M0, 2 M1, 3 RXD, 4 TXD, 5 AUX, 6 VCC, 7 GND.
  - Modül doğrudan takılırsa AUX çıkışı 3V3'e, VCC GND'ye denk gelir, modülün GND'si hiçbir yere bağlanmaz. Modül çalışmaz ve hasar görebilir.
  - M0/M1 sabit GND'de olduğu için modül devre üzerindeyken yapılandırılamaz (mod 3). AUX MCU'ya gelmiyor.
- **Düzeltme:** J3 aynı yerde 7 pinli başlık oldu (`PinHeader_1x07_P2.54mm_Vertical`, pin 1 eski konumunda). Sıra modülle birebir:

| J3 | E220 | Hat | MCU |
|---|---|---|---|
| 1 | M0 | `/E220_M0` | PC10 (pin 78) |
| 2 | M1 | `/E220_M1` | PC12 (pin 80) |
| 3 | RXD | `/UART3_TX` | PB10 (USART3_TX) |
| 4 | TXD | `/UART3_RX` | PB11 (USART3_RX) |
| 5 | AUX | `/E220_AUX` | PD9 (pin 56, EXTI9) |
| 6 | VCC | `/5V` | — |
| 7 | GND | GND | — |

  - M0, M1 ve AUX, B.Cu üzerinden via'larla MCU'ya yönlendirildi.
  - **Firmware:** PC10/PC12 çıkış (M1=M0=0 normal mod, M1=M0=1 yapılandırma modu); PD9 giriş + EXTI (AUX düşük = modül meşgul). Açılışta M0/M1'i hemen istenen moda çekin.

### 3. E220 (1 W) 3.3 V hattan besleniyor — ✅ Düzeltildi
- **Konum:** J3 pin 5 → `/3.3V`.
- **Sorun:** Üretici VCC aralığını 3.0–5.5 V olarak veriyor ve tam çıkış gücü için en az 5.0 V öneriyor. Modül 30 dBm gönderimde yaklaşık 620 mA çekiyor. 3V3 hattı baştan sona 0.2–0.25 mm izlerden oluşuyor (toplam ~314 mm). Gönderim darbeleri MCU ve sensör beslemesinde gerilim düşümü, gürültü ve brown-out riski yaratır; 3.3 V'ta çıkış gücü de düşer.
- **Düzeltme:**
  - U1 **LM2596S-3.3 → LM2596S-5**. Buck çıkışı (L1 → C1 220 µF) artık `/5V` hattı; FB hattı (U1 pin 4 → C1) aynen kaldı.
  - Yeni **U5 AP7361C-33E** (1 A LDO, SOT-223; pin 1 IN, 2/tab GND, 3 OUT): 5 V'tan MCU, sensörler ve diğer başlıklar için 3.3 V üretir. Girişte C16 10 µF, çıkışta C17 10 µF (0805). Tab, GND dökümüne ve iki via ile B.Cu GND'ye bağlı.
  - J3'ün yanına **C18 100 µF** (tantal, EIA-3528-21) toplu kondansatör.
  - 5 V güç yolu (L1 → C1 / J3 pin 6 / U5) **1.0 mm**, U5 girişi 0.8 mm. LDO çıkışı mevcut 3.3 V ağına iki noktadan bağlandı (MCU tarafına B.Cu, sağ taraftaki 3.3 V hattına F.Cu üzerinden), 0.5–0.8 mm.
  - UART seviyesi 3.3 V olarak kaldı.
- **Kalan elektriksel kontroller:**
  - C1 220 µF artık 5 V'ta: gerilim değeri ≥10 V (16 V önerilir), düşük ESR.
  - L1 33 µH'yi LM2596-5.0 endüktans seçim grafiğiyle kontrol edin (Vin maks. 12.6 V, yük ~1 A).
  - C18 için ≥10 V seçin; konnektördeki ani akım darbelerine karşı polimer tantal tercih edin.
  - U5 sipariş kodu **AP7361C-33E-13** olmalı; `-33ER` (SOT223R) varyantının pin sırası farklı. Kayıp güç (5 − 3.3) V × yük akımı: ~200 mA'de ~0.35 W, SOT-223 için uygun.
  - 2S LiPo boşalmaya yaklaşınca (Vin ≈ 6–6.5 V altı) LM2596'nın düşme gerilimi yüzünden 5 V hattı düşer; E220 3.0–5.5 V aralığında çalışmayı sürdürür ama çıkış gücü azalır.

---

## Önemli

### 4. BNO055 yapılandırma pinleri ve dekuplajı — ✅ Düzeltildi (2026-11-27)
- **Yapılan:**
  - COM2 (pin 18) → GND.
  - nBOOT_LOAD_PIN (pin 4) → yeni R4 10 kΩ ile 3.3 V'a (`/BNO_BOOT`).
  - nRESET (pin 11) → U2 PD8 (pin 55, `/BNO_nRST`) + yeni R5 10 kΩ pull-up.
  - INT (pin 14) → U2 PB14 (pin 53, `/BNO_INT`).
  - U3 yeniden konumlandırıldı; C8 CAP pininin, C9 VDD (pin 3) ve C10 VDDIO (pin 28) pinlerinin ~2 mm yanında. Bölge yeniden yönlendirildi.
  - ERC, DRC ve şema eşleşmesi temiz (0 ihlal, 0 bağlantısız).
  - **Firmware:** PD8 çıkış (düşük = BNO055 reset), PB14 giriş + EXTI14 (yükselen kenar).
- **Konum:** U3.
- **Sorunlar:**
  - COM2 (pin 18) boşta. I2C modunda GND'ye bağlanmalı (referans tasarımlarda GND'de).
  - nBOOT_LOAD_PIN (pin 4) boşta. Bosch uygulama notu 10 kΩ pull-up öneriyor.
  - nRESET (pin 11) ve INT (pin 14) bağlı değil (README).
  - CAP (pin 9) kondansatörü C8, pinden 13.3 mm uzakta.
  - VDD (pin 3) en yakın kondansatöre 8.8 mm, VDDIO (pin 28) 7.7 mm uzakta (README).
- **Öneri:** COM2 → GND; nBOOT_LOAD_PIN → 10 kΩ ile VDDIO; nRESET → MCU GPIO (+ pull-up); INT → MCU EXTI. C8'i CAP pininin, 100 nF'leri VDD/VDDIO pinlerinin hemen yanına alın. COM2 ve nBOOT_LOAD_PIN davranışını datasheet ile teyit edin.

### 5. MCU (STM32F407) dekuplajı ✅
**Konum:** U2. Pin → aynı nette en yakın kondansatör:

| Pin | En yakın kondansatör | Mesafe |
|---|---|---|
| VCAP_1 (49) | C7 | 5.4 mm |
| VCAP_2 (73) | C6 | **16.0 mm** |
| VDD_50 | C13 | **10.2 mm** |
| VDD_75 | C9 (sensör bölgesindeki kondansatör) | **15.1 mm** |
| VDD_100 | C11 | **11.3 mm** |
| VDD_11 / VDD_19 / VDD_28 | C11 / C11 / C12 | 5.1 / 4.3 / 4.0 mm |
| VDDA (22) / VREF+ (21) | C11 | 4.8 / 4.6 mm |

- **Sorun:** VCAP_2 kondansatörünün uzak olması çekirdek regülatöründe kararsızlık ve rastgele reset riski yaratır. Pin 50/75/100 çevresinde yakın kondansatör yok; birkaç pin aynı kondansatörü (C11) paylaşıyor. MCU yanında 4.7 µF toplu kondansatör ve VDDA/VREF+ için ayrı filtre yok (README: C14/C15 MCU'nun yanında değil).
- **Öneri:** Her VDD pinine 1–2 mm içinde 100 nF; VCAP_1/VCAP_2'ye pinin dibinde 2.2 µF (düşük ESR); MCU yanında 4.7 µF; VDDA/VREF+ için ferrit + 1 µF + 100 nF.
- **Yapılan (2026-11-27):**
  - Şema: VDDA/VREF+ 3.3V'tan ayrıldı; yeni `/VDDA` neti FB1 (600 Ω@100 MHz, 0805) üzerinden beslenir, C21 1 µF + C22 100 nF ile filtrelenir. Yeni C19 100 nF (pin 75) ve C20 4.7 µF toplu kondansatör eklendi. ERC 0.
  - PCB: C6 → VCAP_2 2.1 mm, C7 → VCAP_1 2.3 mm, C13 → VDD_50 2.0 mm, C19 → VDD_75 2.9 mm, C14 → VDD_100 3.8 mm, C22 → VDDA/VREF+ 2.2/2.4 mm (merkezden merkeze, pad'e). C20 pin 50 yanında. Her kondansatörün GND'si kendi via'sıyla iç GND düzlemine. DRC 0 ihlal, 0 bağlantısız, şema eşleşmesi temiz.
  - C6/C7 = 2.2 µF; siparişte düşük ESR X7R/X5R seçilmeli.

### 6. HSE kristal yerleşimi — ✅ Düzeltildi (2026-11-27)
- **Yapılan:** Y1 artık SMD 3225 4 pinli (Crystal_GND24, pin 2/4 GND), U2'nin PH0/PH1 pinlerinin ~4 mm yanında. PH0/PH1 viasız ve kısa; C4/C5 kristalin hemen yanında. NRST yolu yeniden çizildi, 3.3V köprüsü eklendi. DRC ve şema eşleşmesi temiz. C4/C5 değeri BOM adımında (madde 12) kristal MPN'sine göre seçilecek; CSS firmware'de açılmalı.
- **Konum:** Y1 (8 MHz, HC49-U dikey), C4, C5, U2 PH0/PH1.
- **Sorun:** Y1 → PH0 17.1 mm, Y1 → PH1 12.3 mm; yük kondansatörleri kristale 8.7 / 11.0 mm. PH0 hattı via'dan geçiyor. ST AN2867, kristal ve kondansatörlerin MCU'ya olabildiğince yakın, viasız ve GND ile çevrili olmasını istiyor. Dikey HC49 kristal roket titreşimine duyarlı.
- **Öneri:** MCU'nun dibine SMD 3225 kristal; yük kondansatörlerini kristalin CL değerine göre hesaplayın (MPN belirtilmediği için 20 pF doğrulanamadı); kristal altında kesintisiz GND. Firmware'de CSS'i (Clock Security System) açın.

### 7. NRST, SWD ve BOOT0 — ✅ Düzeltildi (2026-11-27)
- **Konum:** U2 pin 14 (NRST), C3, R1, J5, U2 pin 94 (BOOT0).
- **Sorun:**
  - C3 (100 nF) NRST pinine 16.4 mm, R1 (10 kΩ) 14.6 mm uzakta. Buck ve 1 W radyonun yakınındaki uzun NRST hattı uçuşta yanlış reset riski taşır.
  - J5 (SWD) yalnızca 3V3, SWDIO, SWCLK, GND içeriyor. NRST ve SWO yok; "connect under reset" yapılamaz.
  - BOOT0 doğrudan GND'de, reset butonu yok. Kilitlenen bir firmware'den kurtarmak zorlaşır.
- **Öneri:** C3'ü NRST pininin dibine alın. NRST'yi (isteğe bağlı olarak SWO/PB3'ü de) SWD konnektörüne ekleyin. BOOT0'a 10 kΩ pull-down + jumper/test pedi koyun.
- **Yapılan (2026-11-27):**
  - C3 (100 nF) NRST pinine ~2 mm mesafede; C3'ün GND ucu via ile düzleme bağlı.
  - J5 artık 1x06: 3V3, SWDIO, SWCLK, GND, NRST, SWO (PB3). Connect-under-reset ve SWO trace mümkün.
  - BOOT0 GND'den ayrıldı: R6 10 kΩ pull-down (pine yakın) + J6 2 pinli jumper (BOOT0–3V3). Jumper takılıyken reset → sistem bootloader'ı.
  - Etkilenen yollar yeniden çizildi; GND dökümündeki iki kopuk adacık dikiş vialarıyla bağlandı. DRC 0, şema eşleşmesi temiz, ERC 0.
  - Reset butonu eklenmedi (NRST J5'ten erişilebilir); istenirse ayrı adımda eklenir.

### 8. LM2596 buck yerleşimi ✅
- **Yapılan (2026-11-27):**
  - Buck kartın alt kenarına toplandı. U1 180° döndürüldü, pinleri L1'e bakıyor.
  - D1 dikey konumda: katot U1 pin 2'ye 5.0 mm, L1'e 3.4 mm (1.5 mm iz).
  - L1, U1'in hemen sağında; C1 L1'in çıkışında.
  - C2 U1'in altında: VIN pin 1'e 8.6 mm (1.0 mm iz); GND ucu tab tarafında.
  - D3 (TVS) C2'nin soluna taşındı.
  - FB, 0.2 mm izle yalnızca C1+ noktasından alındı. VIN ve 5V izleri 1.0 mm.
  - BNO055'e uzaklık: U1 29.4 mm, D1 29.3 mm, L1 27.9 mm (önceden 19.4 / 13.2 / 22.3 mm).
  - GND zon sınırı y=83'te bitiyordu, buck altında zemin yoktu. Zon kart kenarına kadar genişletildi; buck altı artık her iki yüzde katı GND.
  - DRC 0, bağlantısız 0.
- **Konum:** U1, C2, D1, L1, C1.
- **Ölçümler:**
  - C2 → U1 VIN 6.6 mm; C2 GND → U1 GND 10.8 mm.
  - D1 katot → U1 çıkış (pin 2) 17.3 mm; D1 anot → U1 GND 21.5 mm.
  - L1 → U1 pin 2 27.5 mm; anahtarlama düğümü toplam iz 38.4 mm.
  - FB (pin 4) → C1 45.2 mm.
  - BNO055 → D1 13.2 mm, → U1 19.4 mm, → L1 22.3 mm.
- **Sorun:** Giriş kondansatörü – anahtar – diyot döngüsü ve anahtarlama düğümü çok büyük: EMI, çınlama ve sensörlerde gürültü. BNO055'in manyetometresi buck'ın manyetik alanına çok yakın.
- **Öneri:** LM2596 datasheet'indeki yerleşime göre C2 ve D1'i U1'e bitişik, L1'i hemen yanına yerleştirin; anahtarlama düğümünü kısa tutun; FB hattını L1 ve anahtarlama düğümünden uzaktan geçirip C1 üzerinden alın. Buck altını kesintisiz GND yapın. BNO055'i buck'tan en az 3–4 cm uzağa taşıyın ya da buck'ı kart kenarına alın.

### 9. Parçalı GND dökümü ✅
- **Yapılan (2026-11-27):**
  - GND zonu madde 8'de tüm karta genişletilmişti. B.Cu artık tek parça bir düzlem (7306 mm²); yanında yalnızca 2 küçük parça var.
  - F.Cu'daki ana olmayan adalar, B.Cu düzlemine 11 via ile bağlandı. Büyük adalara (60–153 mm²) ikişer via kondu.
  - Bağlanmayan küçük parçalar (≤17 mm²) MCU ve BNO055 çevresindeki pad uzantıları; bunlar padleri üzerinden bağlı. BNO055 ve MS5611'in altına bilerek via konmadı.
  - Kart geneline yaklaşık 7 mm aralıkla 110 GND dikiş viası eklendi. Vialar her iki yüzün ana düzlemine oturuyor, padlerden ve courtyard'lardan uzak.
  - GND via sayısı 34'ten 155'e çıktı. DRC 0, bağlantısız 0.
- **Sorun:** GND dökümü parçalı (F.Cu'da 10 ada, kartta toplam 20 GND via). README'deki "her iki yüzde katı GND" ifadesiyle çelişiyor. Dönüş akımları uzun yollar izliyor, buck gürültüsü sensörlere taşınıyor.
- **Öneri:** B.Cu'yu kesintisiz GND düzlemi yapın, sinyalleri mümkün olduğunca F.Cu'da yönlendirin, yalıtılmış adaları kaldırın; buck, MCU ve sensörler çevresinde via dikişi yapın.

### 10. Güç izi genişlikleri ve netclass ✅
- **Yapılan (2026-11-27):**
  - `Power` netclass'ı eklendi: iz 0.5 mm, boşluk 0.2 mm, via 0.8/0.4 mm. Desen ataması: `/3.3V`, `/5V`, `Net-(D2-K)`, `Net-(D2-A)`.
  - Güç izleri 0.2 mm boşluk kontrolüyle tek tek genişletildi:
    - VIN (D2 öncesi ve sonrası): 0.6 → 1.0 mm. Eski 0.2 mm'lik daralma madde 8'de kalkmıştı.
    - /5V: U5 girişindeki 0.8 mm'lik kısım 1.0 mm oldu.
    - /3.3V: 149 mm 0.5 mm, 44 mm 0.3–0.4 mm oldu. Yalnızca MCU'nun ince adımlı pinlerine giren yaklaşık 25 mm 0.2–0.25 mm kaldı.
  - LM2596 FB hattı (/5V, 0.2 mm) bilerek ince bırakıldı.
  - DRC 0, bağlantısız 0.
- **Sorun:** Projede yalnızca `Default` netclass var (0.2 mm iz, 0.15 mm boşluk). `/3.3V` hattının tamamı 0.2 / 0.25 mm. VIN (`Net-(D2-K)`) hattında, F.Cu'da (63.1, 66) → (63.275, 65.825) arasında 0.2 mm'lik bir daralma var; README VIN izlerinin 0.6 mm olduğunu söylüyor.
- **Öneri:** `Power` netclass'ı tanımlayın (VIN / 5V / 3V3 için ≥0.5–1.0 mm) ve netclass desenleriyle atayın. VIN'deki daralmayı düzeltin.
- **Durum (2026-11-26):** Kısmen. 5 V güç yolu 1.0 mm yapıldı. E220 artık 5 V'tan beslendiği için 3.3 V hattının akımı MCU ve sensörlerle sınırlı, ancak ağın eski kısmı hâlâ 0.2/0.25 mm. `Power` netclass'ı tanımlanmadı, VIN daralması duruyor.

### 11. Sensör ve analog besleme gürültüsü ✅
- **Sorun:** LM2596 çıkışı filtresiz olarak doğrudan VDDA/VREF+, MS5611 ve BNO055'e gidiyor. MS5611'in 24 bit ADC'si ve MCU ADC'si buck dalgalanmasından etkilenir.
- **Öneri:** Buck sonrasına düşük gürültülü bir LDO, ya da en azından analog/sensör beslemesine ferrit + kondansatör filtresi.
- **Durum (2026-11-26):** Kısmen. 3.3 V artık buck sonrasındaki AP7361C LDO'dan geliyor (madde 3); LDO buck dalgalanmasını büyük ölçüde bastırır. VDDA/VREF+ için ferrit + kondansatör filtresi hâlâ önerilir.
- **Yapılan (2026-11-27):** VDDA/VREF+ ferrit + kondansatör filtresi (FB1, C21 1 µF, C22 100 nF) madde 5'te eklendi. BNO055'in (U3) C9/C10'u ~2 mm, LDO'nun C16/C17'si 2–3 mm mesafede. MS5611'de (U4) yerel dekuplaj yoktu (en yakın C19, 4.9 mm): VDD pinlerinin ~2 mm yakınına C23 100 nF 0603 eklendi, 3.3 V 0.25 mm izle bağlandı, GND tarafına via konuldu. ERC 0, DRC 0, parite 0.

---

## Küçük / BOM / Üretim

12. ✅ **BOM alanları eksik:** Şemada yalnızca Reference/Value/Footprint/Datasheet/Description alanları var; MPN, üretici ve gerilim değeri yok. C1 (220 µF) için gerilim ve ESR belirtilmemiş (LM2596 düşük ESR'li çıkış kondansatörü ister). Kristalin CL değeri bilinmediği için C4/C5 (20 pF) doğrulanamıyor. C2 100 µF / 35 V artırılabilir (README).
    - **Yapılan (2026-11-27):** Tüm 46 bileşene şemada ve PCB'de gizli `Manufacturer` / `MPN` / `Spec` alanları eklendi (BOM çıktısında boş MPN yok). C1: EEU-FR1E221 (220 µF 25 V low-ESR), C2: EEU-FR1V101 (100 µF 35 V), C18: T491B107M010AT (10 V), U5: AP7361C-33E-13, U1: LM2596S-5.0/NOPB. Y1 için CL = 18 pF seçildi (ABM8-8.000MHZ-B2-T); C4/C5 bu yüzden 20 pF → 27 pF C0G yapıldı (CL ≈ 27/2 + ~4.5 pF parazitik). Sipariş öncesi: MPN'ler, C1/C2 kılıf çapı ile bacak aralığı (D8 P3.5 / D10 P5.0) ve L1 33 µH değeri distribütörde/datasheet'te doğrulanmalı.
    - **Doğrulama (2026-11-28):** C1 EEU-FR1E221 Ø8 × 11.5 mm, P3.5 → `CP_Radial_D8.0mm_P3.50mm` ile uyumlu. C2 sonradan 63YXF100MEFC10X12.5 (100 µF 63 V, Ø10 × 12.5 mm, P5.0) yapıldı → `CP_Radial_D10.0mm_P5.00mm` ile uyumlu. C18 T491B107M010AT 10 V, 3.3 V hatta 3× pay var. L1 SRR1260A-330M (33 µH): LM2596-5.0 seçim grafiğinde 7–15 V giriş ve kartın yükü (E220 tepe akımı ~0.6 A + lojik + buzzer, toplam 1.5 A'nın altında) için 33 µH bölgesinde. U5 BOM'da AP7361C-33E-13 (C500795), -33ER değil. Kapandı. ERC 0, DRC 0, parite 0.
13. ✅ **D3 (SMBJ15A):** Şemada `Device:D_Zener` sembolüyle çizilmiş (`D_TVS` kullanın). Çalışma gerilimi 15 V; 4S LiPo (16.8 V) kullanılırsa TVS iletime girer. Giriş gerilim aralığını README'de ve şemada belirtin.
    - **Yapılan (2026-11-27):** KiCad'in `Device:D_TVS` sembolü çift yönlü (A1/A2), SMBJ15A ise tek yönlü; bu yüzden `D_TVS` kutupları yanlış gösterirdi. Katot/anot gösteren zener çizimi korundu, Description "Unidirectional TVS diode, Vrwm 15V, 600W" ve Spec alanı şemada ve PCB'de güncellendi. Kutup doğrulandı: pad 1 (K) VIN'de, pad 2 (A) GND'de. Şemaya giriş aralığı notu eklendi (7–12.6 V, 2S–3S, mutlak üst sınır 15 V; 4S için D3 → SMBJ18A); README aynı bilgiyle güncellendi. ERC 0, DRC 0, parite 0.
14. ✅ **Gerber iş dosyası:** `.gbrjob` dosyasında yüzey kaplaması "None", revizyon "rev?". İnce adımlı LGA kılıflar (BNO055 0.5 mm, MS5611) için ENIG belirtin; title block'a revizyon ve tarih girin.
    - **Yapılan (2026-11-27):** PCB stackup'ta yüzey kaplaması ENIG, maske yeşil, serigrafi beyaz yapıldı. PCB'ye title block eklendi; şemadaki title block da güncellendi (rev A1, 2026-11-27, "2 katman, FR4 1.6 mm, 1 oz Cu, ENIG"). Rev B adı ayrı tasarım taslağı RevB_taslak için ayrıldığı için A1 seçildi. `Avionics_Flight_Computer_gerber.zip` güncel kartla yeniden üretildi: .gbrjob'da Finish "ENIG" ve Revision "A1"; PTH 236 delik (0.3 / 0.8 / 1.0 mm), NPTH 4 delik (3.2 mm). DRC 0.
15. ✅ **Silkscreen:** J1–J5 üzerinde pin adları yok. Özellikle J2 (UART2 RX/TX) ve J3'te ters bağlama riski var. J3 artık E220 ile aynı sırada; yine de pin adları ve pin 1 işareti eklenmeli.
    - Yapılan (2026-11-27): J1–J6'nın her pinine üst serigrafide kısa ad eklendi (29 yazı, 0.8 mm; J1'de yer dar olduğu için 0.7 mm). Örnek: J1 3V3/GND/SCK/MOSI/MISO/CS/NC/NC, J2 3V3/GND/RX/TX, J3 M0/M1/TX/RX/AUX/5V/GND, J4 VIN/GND, J5 3V3/DIO/CLK/GND/RST/SWO, J6 B0/3V3. Pin 1 kare pad ve footprint köşe işaretiyle belli. Kart yazısı "Rev A1 - 2026" yapıldı. README pin tablosu (J5 6 pin, J6, SWO=PB3, BOOT0) güncellendi. DRC 0, gerber zip yeniden üretildi.
16. ✅ **Montaj delikleri:** H1–H4 düzgün bir dikdörtgen üzerinde değil; roket kızağı / mekanik çizimle karşılaştırın.
    - Yapılan (2026-11-27): Delikler her kenardan 4.0 mm içeride, 101.5 × 64.5 mm (merkezden merkeze) dikdörtgene alındı: H1 (32.5, 26.75), H2 (134.0, 26.75), H3 (32.5, 91.25), H4 (134.0, 91.25). Eski konumlar 0.25–1.5 mm kaymıştı. Referans yazıları deliklerin yanına (kart içine) alındı. DRC 0, gerber zip yeniden üretildi. **Açık:** Kızak / mekanik çizim elimizde yok; sipariş öncesi bu ölçü kızakla karşılaştırılmalı.
17. ✅ **DRC/ERC ayarları:** DRC'de `footprint_filters_mismatch`, `footprint_type_mismatch`, `missing_courtyard`, `track_not_centered_on_via`, `tuning_profile_track_geometries`; ERC'de `footprint_filter`, `four_way_junction`, `simulation_model_issue`, `single_global_label` kontrolleri yok sayılıyor. README'deki "ERC/DRC 0/0" bu yüzden tam güvence vermiyor. **Güncelleme:** Düzeltmelerden sonra KiCad 10.0.8'de çalıştırıldı (ERC 0; DRC 0 ihlal / 0 bağlanmamış / 0 parity); bu kontroller hâlâ yok sayılıyor.
    - Yapılan (2026-11-27): Projede yok sayılan 9 kontrolün hepsi (KiCad varsayılanı "ignore") "warning" yapıldı; artık hiçbir kontrol yok sayılmıyor. KiCad 10.0.8 sonucu: ERC 0 hata / 0 uyarı, DRC 0 ihlal / 0 bağlanmamış / 0 footprint hatası (parity dahil). README durum satırı güncellendi.
18. ✅ **Bilgi — gerber tutarlılığı (güncellendi):** Orijinal zip KiCad 10.0.4 ile 2026-11-21'de üretilmişti (87 PTH). Düzeltmelerden sonra KiCad 10.0.8 ile 2026-11-26'da yeniden üretildi: 98 PTH (0.3 mm ×67, 0.8 mm ×4, 1.0 mm ×27) + 4 NPTH (3.2 mm), 2 katman, 1.6 mm, 109.55 × 72.55 mm. `.gbrjob`'da yüzey kaplaması ve revizyon hâlâ boş (madde 14).
    - Güncel durum (2026-11-27, madde 15–17 sonrası): Zip KiCad 10.0.8 ile yeniden üretildi, 12 dosya (9 gerber, PTH/NPTH ayrı 2 drill, gbrjob). 236 PTH (0.3 mm ×203 via, 0.8 mm ×2, 1.0 mm ×31) + 4 NPTH (3.2 mm, H1–H4). 2 katman, 1.6 mm, kart 109.5 × 72.5 mm (gbrjob kenar çizgisi kalınlığıyla 109.55 × 72.55 yazar). gbrjob: Finish ENIG, Revision A1. Not: Kart her değiştiğinde zip yeniden üretilmeli; zip ile .kicad_pcb aynı committe tutuluyor.

---

## İşlevsel eksikler

19. ✅ **Kurtarma (pyro) çıkışı yok:** MOSFET sürücü, süreklilik (continuity) ölçümü ve arming yok. Paraşüt bu karttan tetiklenecekse kritik.
    - **Düzeltme (2026-11-27):** iki low-side pyro kanalı eklendi. Q1/Q2 AO3400A (SOT-23), gate'te 100 Ω seri (R7/R8) ve 100 kΩ pull-down (R9/R10). Tetik PE7/PE8. J7 (JST-XH) arming anahtarı VBAT → PYRO_V; J8/J9 (JST-XH) ateşleyiciler PYRO_V ile PYRO1/2_OUT arasında. Süreklilik: OUT → 100k/10k bölücü (R11–R14) → PC5/PB0 (ADC). Arming ölçümü: PYRO_V → 100k/10k (R15/R16) → PB1. Güç izleri 1.0 mm, /VBAT, /PYRO_V, /PYRO1_OUT ve /PYRO2_OUT Power netclass'ında. ERC 0, DRC 0/0/0.
20. ✅ **Kart üstü kayıt belleği yok:** Yalnızca J1 SPI başlığı var (3V3, GND, SCK, MOSI, MISO, CS ve 2 boş pin; tek CS — README). Kart üstüne SPI flash (ör. W25Q128) ya da microSD eklemek titreşimde daha güvenilir.
    - **Düzeltme (2026-11-27):** U6 W25Q128JVSIQ (16 MiB SPI NOR, SOIC-8 208 mil) kartın sol tarafına eklendi. SPI1 hattını J1 ile paylaşır, kendi CS'i PE2 (FLASH_CS). R17 10k CS'i resette yüksekte tutar, R18 10k WP ve HOLD'u 3.3 V'a çeker (standart SPI), C24 100 nF VCC'nin yanında. PC4 pinine izler sıkışık olduğu için ulaşılamadı, bu yüzden PE2 seçildi. ERC 0, DRC 0/0/0.
21. ✅ **Batarya gerilim ölçümü yok:** VIN hiçbir ADC girişine gitmiyor; gerilim bölücü + ADC ekleyin.
    - **Düzeltme (2026-11-27):** VBAT (D2 sonrası) → R19 100k / R20 22k bölücü → PA1 (ADC123_IN1, VBAT_SENSE). Oran 22/122 = 0.180: 15 V → 2.70 V, 12.6 V → 2.27 V (ADC 3.3 V sınırının altında). C25 100 nF ADC girişini süzer. Firmware: VBAT = V_ADC × 5.545. Parçalar J2'nin altında, 0805. ERC 0, DRC 0/0/0.
22. ✅ **Arayüz ve güç:** Durum LED'i, buzzer, USB, güç anahtarı ve sigorta yok. 5 V hattı eklendi (madde 3).
    - **Düzeltme (2026-11-28):** J4 → J10 (JST-XH, harici güç anahtarı, VIN_RAW → VIN_SW) → F1 (MF-MSMF250/16X-2, 2.5 A PTC, 1812) → D2. J11 USB-C (HRO TYPE-C-31-M-12, LCSC C165948; ilk seçilen GCT USB4105-GF-A stokta olmadığı için değiştirildi) PA11/PA12'ye (USB FS, DFU de kullanılabilir); U7 USBLC6-2SC6 ESD koruması, R21/R22 5.1k CC pull-down, D4 PMEG4010CEH ile VBUS → 5V. D5 yeşil güç LED'i (3.3 V, R23 1k), D6 sarı durum LED'i PD12'de (R24 1k). BZ1 5 V aktif buzzer, Q3 AO3400A ile PD13'ten sürülür (R25 100 Ω, R26 100k pull-down, D7 1N4148W flyback). HRO ayak izi özel DRC kuralı gerektirmiyor; GCT için eklenen `.kicad_dru` dosyası 2026-11-28'de silindi. DRC'de kalan tek uyarı J11 `lib_footprint_mismatch`; serigrafi kart kenarında bilerek kırpıldığı için, zararsız. Kart başlığı arka silkscreen'e alındı. ERC 0, DRC 0/0/0.
23. ✅ **Mekanik dayanım:** 2.54 mm pin başlıkları ve jumper kablolar titreşimde gevşer; kilitli konnektörler (JST-GH, PicoBlade vb.) kullanın. HC49 kristal ve radyal elektrolitik kondansatörler (C1, C2) yapıştırılmalı ya da SMD muadilleri seçilmeli. MS5611 ışığa ve hava akımına duyarlı; üstüne opak köpük koyun.
   - **Düzeltme (2026-11-28):** J1–J4 sürtünme kilitli Molex KK-254 başlıklara geçirildi (22-27-2081/2041/2071/2021; karşılığı 22-01-30N7 gövde + 08-50-0114 pin). Ayak izleri proje kütüphanesi `Connector_AFC.pretty` içinde. J5 (SWD) ve J6 (BOOT0) yalnızca tezgâh kullanımı için pin başlık olarak kaldı. Kristal zaten SMD (ABM8), kartta HC49 yok. C1/C2 RTV ya da epoksiyle yapıştırılacak, U4 (MS5611) üstüne opak açık hücreli köpük konacak (README montaj notu). DRC 0, ERC 0.

---

## Kaynaklar
- [Arduino ASX00002 şeması (BNO055 bağlantısı)](https://docs.arduino.cc/resources/schematics/ASX00002-schematics.pdf)
- [Bosch BNO055 uygulama notu AN007](https://www.bosch-sensortec.com/media/boschsensortec/downloads/application_notes_1/bst-bno055-an007.pdf)
- [Adafruit BNO055 pinouts](https://learn.adafruit.com/adafruit-bno055-absolute-orientation-sensor/pinouts?view=all)
- [Bosch topluluk: BNO055 KiCad kütüphanesi](https://community.bosch-sensortec.com/t5/MEMS-sensors-forum/BNO055-schematic-library-for-KiCAD-unclear/m-p/102183)
- [Bosch topluluk: BNO055 power-on reset](https://community.bosch-sensortec.com/t5/MEMS-sensors-forum/BNO055-power-on-reset-issues/m-p/8665)
- [adom wiki: BNO055](https://wiki.adom.inc/ray/bno055)
- [flux.ai: BNO055](https://www.flux.ai/vasyl/bno055~40q.md)
- [mbed BNO055 breakout şeması](https://developer.mbed.org/media/uploads/kenjiArai/breakout.pdf)
- [EBYTE E220-400T30D parametreler](https://www.cdebyte.com/products/E220-400T30D/1#Parameters)
- [EBYTE E220-400T30D pin tanımı](https://www.cdebyte.com/products/E220-400T30D/2#Pin)
- [Cirkit Designer: EBYTE E220](https://docs.cirkitdesigner.com/component/d435cb90-3540-4c19-91c0-af025f9eb3db/ebyte-e220-400t22d)
- [Diodes AP7361EA datasheet (AP7361 ailesi SOT223 / SOT223R pin sırası)](https://www.mouser.com/pdfDocs/AP7361EA.pdf)
- [TI LM2596 datasheet](http://www.ti.com/lit/ds/symlink/lm2596.pdf)
