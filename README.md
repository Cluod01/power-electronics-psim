<div align="center">

<b>🇹🇷 Türkçe</b> | <a href="./README.en.md">🇬🇧 English</a>

</div>

# Power Electronics PSIM Simulations

Altair PSIM / Powersim PSIM ve Proteus ortamlarında hazırlanmış, topolojiye göre düzenlenmiş **28 adet güç elektroniği devre simülasyonu** (27 Altair/Powersim PSIM + 1 Proteus 8.17 şema & PCB). Koleksiyon; temel ölçüm devrelerinden diyotlu/tristörlü doğrultuculara, DC-DC dönüştürücülere, tek/üç fazlı SPWM invertörlere, `dq`/`PQ` kontrollü şebeke bağlantılı yapılara, tek fazlı PLL simülasyonuna ve 12V DC 555 timer dimmer devresine kadar uzanır.

## Klasör Yapısı

```text
power-electronics-psim/
├── 01-fundamentals/                             # Temel güç ölçümü ve AC kaynaklar (2 dosya)
├── 02-diode-rectifiers/                         # Diyotlu doğrultucular ve karşılaştırmalar (4 dosya)
├── 03-controlled-rectifiers-and-ac-controllers/ # Tristörlü/triaklı doğrultucu ve AC kontrol (9 dosya)
├── 04-dc-dc-converters/                         # MOSFET tabanlı PWM ve PI kontrollü dönüştürücüler (3 dosya)
├── 05-inverters-and-grid-control/               # Tek/üç fazlı invertörler, dq/PQ kontrol ve PLL (9 dosya)
├── 06-proteus-circuits/                         # Proteus şema ve PCB tasarımları (1 dosya)
├── .gitignore
├── README.md
└── README.en.md
```

## 01 — Temel Ölçüm ve AC Kaynaklar (`01-fundamentals/`)

| Dosya | Açıklama | PSIM | Başlıca Bloklar |
| --- | --- | :---: | --- |
| [`01-dc-rc-power-measurement.psimsch`](01-fundamentals/01-dc-rc-power-measurement.psimsch) | DC RC devresinde RMS ve wattmetre ile güç analizi | 26.0 | `VDC`, `Capacitor`, `Resistor`, `RMS`, `Wattmeter` |
| [`02-single-and-three-phase-ac-sources.psimsch`](01-fundamentals/02-single-and-three-phase-ac-sources.psimsch) | Tek ve üç fazlı sinüzoidal AC kaynak ve ölçüm devreleri | 26.0 | `VSIN`, `VSIN3`, `VP`, `VP2`, `IP` |

## 02 — Diyotlu Doğrultucular (`02-diode-rectifiers/`)

| Dosya | Açıklama | PSIM | Başlıca Bloklar |
| --- | --- | :---: | --- |
| [`01-single-phase-full-wave-rectifier.psimsch`](02-diode-rectifiers/01-single-phase-full-wave-rectifier.psimsch) | Tek fazlı tam dalga diyotlu doğrultucu | 11.1.3 | `VSIN`, `DIODE`, `Resistor` |
| [`02-three-phase-diode-rectifier.psimsch`](02-diode-rectifiers/02-three-phase-diode-rectifier.psimsch) | Üç fazlı diyotlu doğrultucu (RL yük) | 11.1.3 | `VSIN3`, `DIODE`, `Inductor`, `Resistor` |
| [`03-single-and-three-phase-diode-rectifiers.psimsch`](02-diode-rectifiers/03-single-and-three-phase-diode-rectifiers.psimsch) | Tek ve üç fazlı köprü diyot doğrultucu uygulamaları | 26.0 | `VSIN`, `VSIN3`, `DIODE1`, `DIODE`, `Inductor`, `Resistor` |
| [`04-diode-and-thyristor-rectifier-comparison.psimsch`](02-diode-rectifiers/04-diode-and-thyristor-rectifier-comparison.psimsch) | Diyotlu ve tristörlü doğrultucu karşılaştırması | 9.1.4 | `VSIN`, `VSIN3`, `VDC`, `DIODE`, `DIODE1`, `THY`, `COMP`, `VSEN`, `RL` |

## 03 — Kontrollü Doğrultucular ve AC Denetleyiciler (`03-controlled-rectifiers-and-ac-controllers/`)

| Dosya | Açıklama | PSIM | Başlıca Bloklar |
| --- | --- | :---: | --- |
| [`01-single-phase-thyristor-circuits.psimsch`](03-controlled-rectifiers-and-ac-controllers/01-single-phase-thyristor-circuits.psimsch) | Tek fazlı temel tristörlü doğrultma devreleri | 9.1.4 | `VSIN`, `VDC`, `THY`, `COMP`, `VSEN`, `RL`, `Inductor`, `Capacitor`, `Resistor` |
| [`02-single-phase-thyristor-rectifier.psimsch`](03-controlled-rectifiers-and-ac-controllers/02-single-phase-thyristor-rectifier.psimsch) | Tetikleme açısı kontrollü tek fazlı tristörlü doğrultucu | 26.0 | `VSIN`, `VDC`, `THY`, `THY1`, `ACTRL`, `COMP`, `VSEN` |
| [`03-single-phase-thyristor-rectifier-power-analysis.psimsch`](03-controlled-rectifiers-and-ac-controllers/03-single-phase-thyristor-rectifier-power-analysis.psimsch) | Tristörlü doğrultucuda RMS ve wattmetre güç analizi | 26.0 | `VSIN`, `VDC`, `THY`, `ACTRL`, `COMP`, `VSEN`, `RMS`, `Wattmeter` |
| [`04-triac-thyristor-ac-voltage-controller.psimsch`](03-controlled-rectifiers-and-ac-controllers/04-triac-thyristor-ac-voltage-controller.psimsch) | Triak ve tristör tabanlı AC gerilim denetleyici | 26.0 | `VSIN`, `TRIAC`, `THY`, `VTRI`, `Resistor` |
| [`05-three-phase-thyristor-rectifier-basic.psimsch`](03-controlled-rectifiers-and-ac-controllers/05-three-phase-thyristor-rectifier-basic.psimsch) | Üç fazlı tristörlü doğrultucu (temel yapı) | 11.1.3 | `VSIN`, `VSIN3`, `VDC`, `THY`, `ACTRL`, `COMP`, `VSEN`, `Resistor` |
| [`06-three-phase-thyristor-rectifier-full-bridge.psimsch`](03-controlled-rectifiers-and-ac-controllers/06-three-phase-thyristor-rectifier-full-bridge.psimsch) | Üç fazlı tam köprü tristörlü doğrultucu | 26.0 | `VSIN`, `VSIN3`, `VDC`, `THY`, `ACTRL`, `COMP`, `VSEN`, `Resistor` |
| [`07-three-phase-thyristor-rectifier-thd-analysis.psimsch`](03-controlled-rectifiers-and-ac-controllers/07-three-phase-thyristor-rectifier-thd-analysis.psimsch) | Üç fazlı tristörlü doğrultucu THD analizi | 26.0 | `VSIN`, `VSIN3`, `VDC`, `THY`, `ACTRL`, `COMP`, `VSEN`, `THD`, `Inductor`, `Resistor` |
| [`08-three-phase-thyristor-rectifier-closed-loop-pi.psimsch`](03-controlled-rectifiers-and-ac-controllers/08-three-phase-thyristor-rectifier-closed-loop-pi.psimsch) | PI kapalı çevrim kontrollü üç fazlı tristörlü doğrultucu | 9.1.4 | `VSIN`, `VSIN3`, `VDC`, `THY`, `PI`, `SUM2`, `COMP`, `VSEN`, `RL`, `Inductor`, `Capacitor` |
| [`09-three-phase-thyristor-ac-controller-report.psimsch`](03-controlled-rectifiers-and-ac-controllers/09-three-phase-thyristor-ac-controller-report.psimsch) | Üç fazlı tristörlü/triaklı AC kontrol devresi | 9.1.4 | `VSIN3`, `VDC`, `THY`, `COMP`, `VSEN`, `RL`, `Resistor` |

## 04 — DC-DC Dönüştürücüler (`04-dc-dc-converters/`)

| Dosya | Açıklama | PSIM | Başlıca Bloklar |
| --- | --- | :---: | --- |
| [`01-mosfet-pwm-converter-pi-control.psimsch`](04-dc-dc-converters/01-mosfet-pwm-converter-pi-control.psimsch) | PI kontrollü MOSFET PWM DC-DC dönüştürücü | 9.1.4 | `VSIN`, `VDC`, `MOSFET`, `DIODE`, `VTRI`, `PI`, `SUM2`, `COMP`, `VSEN`, `RL`, `Inductor`, `Capacitor` |
| [`02-mosfet-converter-current-voltage-pi.psimsch`](04-dc-dc-converters/02-mosfet-converter-current-voltage-pi.psimsch) | Akım ve gerilim algılayıcılı PI kontrollü MOSFET dönüştürücü | 9.1.4 | `VSIN`, `VDC`, `MOSFET`, `DIODE`, `DIODE1`, `VTRI`, `PI`, `SUM2`, `COMP`, `VSEN`, `ISEN`, `RL` |
| [`03-mosfet-converter-dual-loop-pi.psimsch`](04-dc-dc-converters/03-mosfet-converter-dual-loop-pi.psimsch) | Çift çevrimli PI kontrollü MOSFET dönüştürücü | 9.1.4 | `VSIN`, `VDC`, `MOSFET`, `DIODE`, `VTRI`, `PI`, `SUM2`, `SUM2P`, `COMP`, `VSEN`, `ISEN`, `RL` |

## 05 — İnvertörler ve Şebeke Kontrolü (`05-inverters-and-grid-control/`)

| Dosya | Açıklama | PSIM | Başlıca Bloklar |
| --- | --- | :---: | --- |
| [`01-single-phase-spwm-inverter.psimsch`](05-inverters-and-grid-control/01-single-phase-spwm-inverter.psimsch) | Tek fazlı MOSFET SPWM invertör (`Simulation Control` notuna bakınız) | 26.0 | `VDC`, `VSIN`, `VTRI`, `MOSFET`, `COMP`, `NOTGATE`, `Inductor`, `Resistor` |
| [`02-single-phase-inverter-dual-loop-pi.psimsch`](05-inverters-and-grid-control/02-single-phase-inverter-dual-loop-pi.psimsch) | Çift çevrimli PI kontrollü tek fazlı DC-AC invertör | 26.0 | `VDC`, `VSIN`, `VTRI`, `SUM2`, `SUM2P`, `PI`, `COMP`, `NOTGATE`, `VSEN`, `ISEN`, `PWM` |
| [`03-three-phase-spwm-inverter-basic.psimsch`](05-inverters-and-grid-control/03-three-phase-spwm-inverter-basic.psimsch) | Üç fazlı taşıyıcı karşılaştırmalı SPWM invertör (temel) | 26.0 | `VDC`, `VTRI`, `COMP3`, `COMP4`, `COMP5` |
| [`04-three-phase-spwm-inverter-filtered.psimsch`](05-inverters-and-grid-control/04-three-phase-spwm-inverter-filtered.psimsch) | LC filtreli üç fazlı SPWM invertör | 26.0 | `VDC`, `VTRI`, `COMP6`, `COMP7`, `COMP8`, `Capacitor`, `Resistor` |
| [`05-three-phase-igbt-inverter-dq-pi.psimsch`](05-inverters-and-grid-control/05-three-phase-igbt-inverter-dq-pi.psimsch) | Üç fazlı IGBT invertör (`dq` ve PI kontrol) | 9.1.4 | `VSIN3`, `VDC_GND`, `IGBT`, `VTRI`, `dqo`, `PI`, `SUM2`, `COMP`, `VSEN`, `ISEN`, `RL` |
| [`06-three-phase-inverter-dq-control.psimsch`](05-inverters-and-grid-control/06-three-phase-inverter-dq-control.psimsch) | Üç fazlı invertör `dqo-abc` dönüşümlü kontrol | 26.0 | `VDC`, `VSIN3`, `VTRI`, `dqo-abc`, `PI`, `SUM2`, `COMP`, `NOTGATE`, `VSEN`, `ISEN` |
| [`07-three-phase-inverter-pq-control-v1.psimsch`](05-inverters-and-grid-control/07-three-phase-inverter-pq-control-v1.psimsch) | Üç fazlı şebeke bağlantılı invertör aktif/reaktif güç (`PQ`) kontrolü v1 | 26.0 | `VDC`, `VSIN3`, `RL3`, `VTRI`, `ABC2DQO`, `DQO2ABC`, `PI`, `SUM2`, `MULT`, `DIVD`, `FILTER_LP1` |
| [`08-three-phase-inverter-pq-control-v2.psimsch`](05-inverters-and-grid-control/08-three-phase-inverter-pq-control-v2.psimsch) | Üç fazlı şebeke bağlantılı invertör aktif/reaktif güç (`PQ`) kontrolü v2 | 26.0 | `VDC`, `VSIN3`, `RL3`, `VTRI`, `ABC2DQO`, `DQO2ABC`, `PI`, `SUM2`, `MULT`, `DIVD`, `FILTER_LP1` |
| [`09-single-phase-pll.psimsch`](05-inverters-and-grid-control/09-single-phase-pll.psimsch) | Tek fazlı PLL devresi (`ms_user0.dll` notuna bakınız) | 11.1.3 | `VSIN`, `VSEN`, `MOSFET`, `DIODE`, `DLL_EXT12`, `Inductor`, `Capacitor`, `Resistor`, `RMS` |

## 06 — Proteus Devreleri (`06-proteus-circuits/`)

| Dosya | Açıklama | Sürüm | Başlıca Bileşenler |
| --- | --- | :---: | --- |
| [`01-dc-12v-555-timer-dimmer.pdsprj`](06-proteus-circuits/01-dc-12v-555-timer-dimmer.pdsprj) | 555 zamanlayıcı tabanlı 12V DC PWM dimmer devresi (ISIS şema + ARES PCB yerleşimi) | Proteus 8.17 | `555`, `POT-HG`, `1N4148`, `12V (BATTERY)`, `LAMP`, `LED`, `TBLOCK` |

## Notlar ve Uyumluluk

- **PSIM sürüm uyumluluğu:** **Altair PSIM 26.0** ve üzeri sürümler tüm `.psimsch` dosyalarını açabilir. Eski sürümler (`9.1.4` / `11.1.3`) yalnızca kendi sürümünde veya daha eski sürümde kaydedilmiş dosyaları açabilir.
- **Proteus dosyaları:** `.pdsprj` proje dosyaları **Proteus 8.17** veya üzeri sürümlerde açılır ve hem şema (ISIS) hem de PCB yerleşimini (ARES) içerir. `*.user.workspace`, `*.pdsbak` ve `*.DBK` dosyaları `.gitignore` ile hariç tutulmuştur.
- **`05-inverters-and-grid-control/01-single-phase-spwm-inverter.psimsch`:** İkili yapı kontrolünde `Simulation Control` (`TIME`) bloğu tespit edilmedi; çalıştırmadan önce PSIM arayüzünden eklenmesi gerekebilir.
- **`05-inverters-and-grid-control/09-single-phase-pll.psimsch`:** Harici **`ms_user0.dll`** bloğuna referans içerir; bu DLL dosyası depoda yer almadığı için farklı bir bilgisayarda doğrudan çalıştırıldığında DLL eksik hatası verebilir.
- Simülasyon çıktı dosyaları (`*.smv`), netlist dosyaları (`*.cct`) ve otomatik yedekler (`.bak`, `*$*$.psimsch`, `*(backup)*.psimsch`) `.gitignore` ile hariç tutulmuştur.
