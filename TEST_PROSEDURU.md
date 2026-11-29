# Test ve Devreye Alma Prosedürü (Rev A1)

Bu doküman, üretimden gelen her Avionics Flight Computer kartının uçuşa hazır olduğunu doğrulamak için izlenecek adımları anlatır. Adımları **sırasıyla** uygulayın. Bir adım başarısız olursa sonraki adıma geçmeyin; sorunu giderip o adımı tekrarlayın.

Pin ve konnektör bilgileri için `README.md` dosyasındaki "Connector Pinout" ve "MCU Pin Assignments" tablolarına bakın. Firmware tarafında pin ayarları `firmware/board_pins.c` ve `firmware/board_pins.h` dosyalarındadır.

## Güvenlik Kuralları (her testte geçerli)

- Pyro testlerinde **gerçek ateşleyici (igniter), barut veya enerjik malzeme kullanmayın**. Yalnızca dummy yük (güç direnci veya küçük lamba) kullanın.
- J7 (ARM) açık değilken hiçbir pyro kanalı ateşlenemez. Programlama, debug ve sensör testleri sırasında J7 **her zaman açık** kalmalıdır.
- İlk enerji vermeyi her zaman akım sınırlı laboratuvar güç kaynağıyla yapın; doğrudan LiPo bağlamayın.
- E220'yi anten takılı değilken yüksek güçte göndermeye zorlamayın. Antensiz göndermek modülün çıkış katına zarar verebilir.
- ESD bileklik ve topraklı çalışma yüzeyi kullanın.

## Gerekli Ekipman

| Ekipman | Kullanım |
|---|---|
| Ayarlanabilir laboratuvar güç kaynağı (0–15 V, akım sınırlı) | İlk enerji ve giriş testleri |
| Multimetre | Kısa devre, gerilim ve direnç ölçümleri |
| Osiloskop (tercihen) | 5 V ripple, kristal, pyro darbesi |
| ST-Link V2/V3 (veya eşdeğer SWD probu) | Programlama ve debug |
| USB-C kablo ve bilgisayar | USB/DFU testi |
| USB-UART dönüştürücü (3.3 V seviye) | UART2 ve E220 testleri |
| İkinci E220-400T30D modülü ve iki 433 MHz anten | Telsiz menzil testi |
| Dummy yük: 2 adet 2.2–4.7 Ω / ≥5 W direnç veya 12 V küçük lamba | Pyro kanal testi |
| Büyüteç veya mikroskop | Görsel kontrol |

## Adım 1 – Görsel ve Montaj Kontrolü (enerjisiz)

1. Kartın PCB'sinde çatlak, delaminasyon veya çizik olmadığını kontrol edin.
2. Lehim köprülerine özellikle şu bölgelerde bakın: U2 (STM32, LQFP-100) bacakları, J11 (USB-C) pinleri, U3 (BNO055, LGA-28), U4 (MS5611, LGA-8) ve U7 (USBLC6).
3. Polariteli parçaların yönünü kontrol edin:
   - **Diyotlar:** D1, D2, D3, D4 ve D7.
   - **LED'ler:** D5 ve D6.
   - **Kapasitörler:** C1 ve C2 elektrolitik, C18 tantal (çizgili uç +).
4. Ürün numaralarını doğrulayın:
   - U1'in **LM2596S-5.0** olduğunu kontrol edin.
   - U5'in **AP7361C-33E-13** olduğunu kontrol edin. -33ER varyantının pin sırası farklıdır.
5. J1–J4 (Molex KK-254) konnektörlerinin düz ve tam oturduğunu, kilit rampalarının doğru yöne baktığını kontrol edin.
6. Dört montaj deliğinin (M3) çapaksız olduğunu ve kızak (sled) delikleriyle hizalandığını kontrol edin. Delikler 101.5 × 64.5 mm aralıklıdır.

## Adım 2 – Kısa Devre Kontrolü (enerjisiz)

Multimetreyi direnç (veya diyot/buzzer) modunda kullanın. Siyah probu GND'ye (örneğin J5 pin 4) koyun.

| Ölçüm noktası | Beklenen | Hata belirtisi |
|---|---|---|
| J4 pin 1 (VIN_RAW) – GND | > 10 kΩ (kapasitör şarj olurken yükselir) | < 100 Ω |
| VBAT (D2 katodu) – GND | > 1 kΩ | < 100 Ω |
| 5 V rayı (C1 + ucu) – GND | > 1 kΩ | < 100 Ω |
| 3.3 V rayı (J5 pin 1) – GND | > 500 Ω (MCU ve sensörler) | < 50 Ω |
| 5 V – 3.3 V | > 100 Ω | ~0 Ω |
| J8 pin 2 (PYRO1_OUT) – GND, J9 pin 2 (PYRO2_OUT) – GND | > 100 kΩ (MOSFET kapalı) | ~0 Ω (Q1/Q2 kısa) |

Bir rayda kısa devre varsa enerji vermeyin; önce kısa devreyi bulun.

## Adım 3 – İlk Enerji (laboratuvar güç kaynağı)

E220 modülü J3'e **takılı olmasın**. MCU henüz programlanmamış olabilir.

1. J10'a (PWR SW) anahtar veya kablo köprüsü takın. J7 (ARM) açık olsun.
2. Güç kaynağını **9.0 V, 100 mA akım sınırı** olarak ayarlayın ve J4'e bağlayın (pin 1 +, pin 2 GND).
3. Akımı izleyin. Programsız kartta beklenen giriş akımı yaklaşık 20–50 mA'dir. Akım sınırına dayanıyorsa enerjiyi hemen kesin.
4. Gerilimleri ölçün:

| Nokta | Beklenen |
|---|---|
| VBAT (D2 sonrası) | VIN − 0.3…0.5 V |
| 5 V rayı (C1, J3 pin 6) | 4.80–5.20 V |
| 3.3 V rayı (J5 pin 1, C17) | 3.25–3.35 V |
| D5 (PWR, yeşil LED) | Yanıyor |

5. Osiloskopla 5 V rayındaki ripple'ı ölçün. Hafif yükte 50 mV tepeden tepeye altında olmalıdır.
6. Akım sınırını 500 mA'e çıkarın. Girişi 7.0 V ile 12.6 V arasında değiştirin; 5 V ve 3.3 V raylarının sabit kaldığını doğrulayın.
7. 5 dakika çalıştırın ve U1, U5, L1 ve D1'i elle veya termal kamerayla kontrol edin. Hiçbiri aşırı ısınmamalıdır.
8. **Ters polarite testi (isteğe bağlı):**
   1. Akım sınırını 100 mA'e düşürün ve girişi ters bağlayın (birkaç saniye).
   2. 5 V ve 3.3 V rayları 0 V kalmalıdır.
   3. Girişi düz bağlayın ve 4. adımdaki ölçümleri tekrarlayın.

## Adım 4 – Yalnız USB ile Besleme

1. Batarya girişini (J4) sökün.
2. J11'e USB-C kablo ile bir bilgisayar veya USB şarj adaptörü bağlayın.
3. Şunları doğrulayın:
   - 5 V rayı yaklaşık 4.5–4.8 V olmalıdır (D4 düşümünden sonra).
   - 3.3 V rayı 3.25–3.35 V olmalıdır.
   - D5 yanmalıdır.
4. VBAT (D2 katodu) yaklaşık 0 V kalmalıdır. USB'nin batarya tarafına geri beslenmediğini bu ölçüm doğrular.
5. Not: USB beslemesi E220'nin tam güçte (30 dBm) göndermesi için yeterli değildir. Telsiz testlerini batarya veya güç kaynağı ile yapın.

## Adım 5 – SWD Bağlantısı ve Programlama

1. ST-Link'i J5'e bağlayın:
   - pin 1: 3V3 (yalnız referans için)
   - pin 2: SWDIO
   - pin 3: SWCLK
   - pin 4: GND
   - pin 5: NRST
   - pin 6: SWO
2. J6 (BOOT0) jumper'ı takılı **olmasın**.
3. Kartı 9 V ile besleyin.
4. STM32CubeProgrammer ile "Connect under reset" seçeneğiyle bağlanın.
   - Device ID **0x413** (STM32F405/407) okunmalıdır.
   - Flash boyutu 1 MB görünmelidir.
5. Test firmware'ini yükleyin. Firmware `HAL_Init()` ve saat ayarından hemen sonra `board_pins_init()` çağırmalıdır.
6. **HSE (8 MHz kristal) kontrolü:**
   1. Saat ayarında HSE + PLL'i 168 MHz SYSCLK olarak açın.
   2. `HAL_RCC_OscConfig()` fonksiyonunun `HAL_OK` döndürdüğünü ve `RCC->CR` registerında HSERDY bitinin 1 olduğunu doğrulayın.
   3. SysTick ile 10 saniyelik bir LED yanıp sönmesini kronometreyle karşılaştırın; fark ±%1'den küçük olmalıdır.
7. Program reset sonrası kendiliğinden çalışmalıdır. Gücü kesip verin ve tekrar kontrol edin.

## Adım 6 – Durum LED'i ve Buzzer

1. PD12'yi 1 Hz ile yakıp söndürün. D6 (STAT, sarı) yanıp sönmelidir.
2. PD13'ü 200 ms süreyle 1 yapın. BZ1 duyulur şekilde ötmelidir.
3. PD13 = 0 iken buzzer tamamen sessiz olmalıdır. Q3 kapalıdır ve R26 gate'i aşağı çeker.

## Adım 7 – I2C Sensörleri (BNO055 ve MS5611)

I2C1'i PB6 (SCL) ve PB7 (SDA) üzerinde 100 kHz ile başlatın. Önce bus taraması yapın: yalnızca **0x28** ve **0x77** adresleri cevap vermelidir.

**BNO055 (U3, adres 0x28):**
1. `0x00` registerını okuyun (CHIP_ID). Değer **0xA0** olmalıdır.
2. `0x36` registerını okuyun (ST_RESULT). Alt 4 bit **0x0F** olmalıdır; bu, ivmeölçer, manyetometre, jiroskop ve MCU self-test'lerinin geçtiğini gösterir.
3. NDOF moduna geçin (`OPR_MODE` = 0x0C). Kartı yavaşça çevirin; Euler açıları (heading, roll, pitch) mantıklı şekilde değişmelidir.

**MS5611 (U4, adres 0x77):**
1. Reset komutu `0x1E` gönderin ve 3 ms bekleyin.
2. PROM'u `0xA0`–`0xAE` adreslerinden okuyun (8 kelime). Kelimeler 0x0000 veya 0xFFFF olmamalı ve CRC-4 kontrolü geçmelidir.
3. D1/D2 dönüşümü yapın (OSR 4096). Sıcaklık oda sıcaklığına ±3 °C yakın, basınç yerel basınca ±2 mbar yakın olmalıdır.
4. Kartı yaklaşık 1 m yukarı kaldırın. Basınç yaklaşık 0.12 mbar düşmelidir.

## Adım 8 – SPI Flash (W25Q128, U6)

1. SPI1'i PA5 (SCK), PA6 (MISO) ve PA7 (MOSI) üzerinde Mode 0, ≤ 21 MHz olarak ayarlayın.
   - PA4 (J1 CS) yüksek kalmalıdır.
   - Flash CS'si PE2'dir.
2. JEDEC ID komutunu (`0x9F`) gönderin. Cevap **EF 40 18** olmalıdır.
3. Bir 4 kB sektörü silin (`0x20`). Bir sayfaya (256 bayt) bilinen bir desen yazın (`0x02`) ve geri okuyun (`0x03`). Veri eşleşmelidir.
4. Gücü kesip verin ve aynı sayfayı tekrar okuyun. Veri korunmuş olmalıdır.
5. J1'e harici bir SPI cihazı (H3LIS331DL) takılıysa:
   1. PE2 yüksekken PA4 ile o cihazın kimliğini okuyun. H3LIS331DL için WHO_AM_I değeri 0x32'dir.
   2. Bu okuma sırasında flash'ın bus'ı bozmadığını doğrulayın.

## Adım 9 – UART2 (J2, GPS)

1. **Loopback testi:** J2 pin 3 (UART2_RX) ile pin 4 (UART2_TX) arasına kablo köprüsü takın. USART2'yi 9600 8N1 ile açın; gönderilen veri aynen geri okunmalıdır.
2. Köprüyü sökün ve NEO-8M GPS modülünü bağlayın. 9600 baud'da NMEA cümleleri (`$GNGGA`, `$GNRMC` ...) alınmalıdır.
3. Açık alanda fix alındığını doğrulayın.

## Adım 10 – E220 LoRa Telsizi (J3, USART3)

Adım 10 için önce enerjiyi kesin. E220-400T30D modülünü J3'e takın ve **anteni bağlayın**. Güç kaynağının akım sınırını en az 1 A yapın, girişi 9 V'ta tutun.

1. Enerji verdikten sonra AUX (PD9) birkaç ms içinde yüksek olmalıdır; `e220_is_busy()` false dönmelidir.
2. **Konfigürasyon okuma:**
   1. `e220_set_mode(E220_MODE_CONFIG)` ile M0 = M1 = 1 yapın. AUX yükselene kadar bekleyin, ardından 2 ms daha bekleyin.
   2. USART3'ü **9600 8N1** ile açın. Konfigürasyon modunda baud her zaman 9600'dür.
   3. `C1 00 08` gönderin. Cevap `C1 00 08` ile başlamalı, ardından 8 bayt parametre gelmelidir: adres, baud, kanal, güç vb.
3. İstenen parametreleri yazın (`C0 ...`): kanal, hava hızı ve güç. Ardından tekrar okuyup doğrulayın.
4. `e220_set_mode(E220_MODE_NORMAL)` ile normal moda dönün. AUX yükselince `e220_aux_ready_flag` true olmalıdır.
5. Gönderim sırasında 5 V rayını osiloskopla izleyin. Düşüm 4.6 V'un altına inmemelidir (C18 tamponu).
6. **Haberleşme testi:**
   1. Aynı ayarlı ikinci E220 modülünü USB-UART ile bilgisayara bağlayın.
   2. İki yönde paket gönderip alın.
   3. Sonra açık alanda menzil testi yapın: hedef mesafede paket kaybını ve RSSI'yi kaydedin.

## Adım 11 – USB (J11)

1. **DFU testi:**
   1. Enerji yokken J6'ya jumper takın (BOOT0 = 1).
   2. USB-C ile bilgisayara bağlayın. Bilgisayar **"STM32 BOOTLOADER"** (VID 0x0483, PID 0xDF11) cihazını görmelidir.
   3. STM32CubeProgrammer'ın USB modunda bağlanıp flash'ı okuyabildiğini doğrulayın.
2. Jumper'ı çıkarın ve gücü kesip verin. Uygulama firmware'i çalışmalıdır.
3. Firmware'de USB CDC (sanal COM port) varsa:
   1. VBUS sense kapalı olacak şekilde ayarlayın; VBUS algılama MCU'ya bağlı değildir.
   2. Bilgisayarda COM portunun göründüğünü ve veri alışverişi yapıldığını doğrulayın.
4. Konnektörü birkaç kez takıp çıkarın; enumerasyon her seferinde başarılı olmalıdır.

## Adım 12 – Batarya Gerilimi Ölçümü (PA1)

1. ADC1 kanal 1'i (PA1) okuyun: VBAT = V_ADC × 122/22 (`VBAT_DIVIDER`).
2. Güç kaynağını 7.0, 9.0, 11.1 ve 12.6 V'a ayarlayın. Her noktada multimetreyle ölçülen VBAT ile ADC sonucunu karşılaştırın.
   - Fark ±%2'den küçük olmalıdır.
   - Fark daha büyükse firmware'de bir kalibrasyon katsayısı girin.
3. Okunan değerleri test kaydına yazın.

## Adım 13 – Pyro Kanalları (en son, dummy yük ile)

**Bu adımda gerçek ateşleyici kullanılmaz.** J8 ve J9'a dummy yük takın.

1. **ARM kapalı (J7 açık):**
   1. ARM sense (PB1) ≈ 0 V okunmalıdır. PYRO_V yoktur.
   2. Süreklilik okumaları (PC5, PB0) ≈ 0 V olmalıdır.
   3. Firmware ateşleme komutu verse bile yükte gerilim olmamalıdır.
2. **ARM açık (J7 kapalı), giriş 9 V:**
   1. ARM sense okumasından PYRO_V'yi hesaplayın: PYRO_V = V_ADC × 11. Sonuç VBAT'a yakın olmalıdır.
   2. Yük takılı kanalda süreklilik ADC'si yaklaşık PYRO_V / 11 okumalıdır (9 V için ≈ 0.8 V).
   3. Yükü çıkarın. Aynı kanal ≈ 0 V okumalıdır; bu durum "ateşleyici yok / kopuk" olarak algılanır.
3. **Ateşleme darbesi:**
   1. Güç kaynağının akım sınırını 3 A yapın.
   2. PE7'yi 500 ms süreyle 1 yapın. PYRO1 yükü enerjilenmelidir (lamba yanar veya direnç ısınır). PYRO2 etkilenmemelidir.
   3. Aynı testi PE8 ve PYRO2 için tekrarlayın.
   4. Osiloskopla darbe süresini ve Q1/Q2 drain gerilimini ölçün. Açıkken drain gerilimi < 0.3 V olmalıdır.
4. **Reset güvenliği:**
   1. Kart reset'te tutulurken (NRST düşük) ve programsız MCU ile ARM açıkken her iki çıkış kapalı kalmalıdır. R9 ve R10 gate'leri aşağı çeker.
   2. Güç verme sırasında yük üzerinde darbe olmamalıdır. Bunu osiloskopla, tek tetikleme (single trigger) modunda kontrol edin.
5. Test bitince J7'yi açın ve dummy yükleri sökün.

## Adım 14 – Çevresel ve Mekanik Kontroller (uçuş öncesi)

1. C1 ve C2'nin RTV silikon veya epoksi ile sabitlendiğini kontrol edin.
2. U4'ün (MS5611) üzerinin opak, açık hücreli süngerle kapatıldığını kontrol edin.
3. J5 ve J6'dan jumper ve kabloların söküldüğünü doğrulayın.
4. Kartı kızakta, uçuş kablolamasıyla, 9–12.6 V bataryadan en az 30 dakika çalıştırın:
   - sensör verisi, flash'a loglama ve telemetri kesintisiz olmalıdır;
   - kart resetlenmemelidir.
5. İmkân varsa titreşim testi yapın; yoksa sert elle sallama testi yapın. Test sırasında konnektörlerin çıkmadığını ve telemetri ile sensör verisinde kopma olmadığını doğrulayın.
6. Soğuk ortamda (buzdolabı, birkaç °C) açılış testi yapın: kristal ve sensörler sorunsuz başlamalıdır.

## Kabul Tablosu

Her kart için bir kopyasını doldurun.

| Kart seri no: | | Test eden: | | Tarih: | |
|---|---|---|---|---|---|

| # | Test | Ölçülen / gözlenen | Sonuç (✔/✘) |
|---|---|---|---|
| 1 | Görsel ve montaj kontrolü | | |
| 2 | Kısa devre kontrolü | | |
| 3a | Giriş akımı (9 V, E220 yok) | ___ mA | |
| 3b | 5 V rayı | ___ V | |
| 3c | 3.3 V rayı | ___ V | |
| 3d | 5 V ripple | ___ mVpp | |
| 3e | PWR LED (D5) | | |
| 4 | Yalnız USB ile besleme | 5 V: ___ V, VBAT: ___ V | |
| 5a | SWD bağlantısı, Device ID 0x413 | | |
| 5b | HSE / 168 MHz | | |
| 6 | STAT LED ve buzzer | | |
| 7a | BNO055 CHIP_ID 0xA0, self-test 0x0F | | |
| 7b | MS5611 PROM CRC, basınç ve sıcaklık | ___ mbar / ___ °C | |
| 8 | W25Q128 JEDEC EF 40 18, yazma ve okuma | | |
| 9 | UART2 loopback ve GPS NMEA | | |
| 10a | E220 konfigürasyon okuma ve yazma | | |
| 10b | E220 haberleşme ve menzil | ___ m, RSSI ___ | |
| 11 | USB DFU ve enumerasyon | | |
| 12 | VBAT ADC hatası (7 / 9 / 11.1 / 12.6 V) | ___ / ___ / ___ / ___ % | |
| 13a | ARM sense ve süreklilik (yük var / yok) | | |
| 13b | PYRO1 ve PYRO2 ateşleme (dummy yük) | | |
| 13c | Reset ve güç verme sırasında çıkış kapalı | | |
| 14 | Uzun süreli çalışma ve titreşim | | |

**Karar:** ☐ Uçuşa uygun  ☐ Düzeltme gerekli: ______________________
