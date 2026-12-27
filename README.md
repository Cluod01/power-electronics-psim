# Power Electronics PSIM Simulations

Altair PSIM / Powersim PSIM ortamında hazırlanmış güç elektroniği devre simülasyonları koleksiyonu. Koleksiyon; tek ve üç fazlı doğrultucular, AC gerilim denetleyiciler, tek ve üç fazlı invertörler, PWM/SPWM, dq/PQ kontrol yapıları ve tek fazlı PLL simülasyonlarını içerir.

## Klasör Yapısı

```text
power-electronics-psim/
├── 01-rectifiers-and-ac-controllers/   # Doğrultucular ve AC kontrol devreleri (11 dosya)
├── 02-inverters-and-pwm/               # Tek/üç fazlı invertörler, SPWM ve dq/PQ kontrol (7 dosya)
├── 03-grid-synchronization-pll/        # Şebeke senkronizasyonu / PLL devreleri (1 dosya)
├── 04-weekly-lab-simulations/          # Haftalık laboratuvar simülasyonları (8 dosya)
├── .gitignore
└── README.md
```

## 01 - Doğrultucular ve AC Kontrol Devreleri (`01-rectifiers-and-ac-controllers/`)

| Dosya | PSIM Sürümü | Başlıca Bloklar / Elemanlar |
| --- | :---: | --- |
| `single-phase-full-wave-rectifier.psimsch` | 11.1.3 | `VSIN`, `DIODE`, `Resistor` |
| `three-phase-diode-rectifier.psimsch` | 11.1.3 | `VSIN3` (3-phase), `DIODE`, `Inductor`, `Resistor` |
| `single-and-three-phase-rectifiers-w3.psimsch` | 26.0 | `VSIN`, `VSIN3` (3-phase), `DIODE1` (1-ph Diode Bridge), `DIODE`, `Inductor`, `Resistor` |
| `single-phase-thyristor-rectifier-w4.psimsch` | 26.0 | `VSIN`, `VDC`, `THY` / `THY1` (1-ph Thyristor), `ACTRL`, `COMP`, `VSEN` |
| `thyristor-rectifier-power-analysis.psimsch` | 26.0 | `VSIN`, `VDC`, `THY`, `ACTRL`, `COMP`, `VSEN`, `RMS`, `Wattmeter` |
| `three-phase-thyristor-rectifier-w6.psimsch` | 11.1.3 | `VSIN`, `VSIN3` (3-phase), `VDC`, `THY`, `ACTRL`, `COMP`, `VSEN`, `Resistor` |
| `three-phase-thyristor-rectifier-w6-v2.psimsch` | 26.0 | `VSIN`, `VSIN3` (3-phase), `VDC`, `THY` (`THY2`, `THY3`, `THY6`, `THY7`), `ACTRL`, `COMP`, `VSEN`, `Resistor` |
| `three-phase-thyristor-rectifier-thd-w6a.psimsch` | 26.0 | `VSIN`, `VSIN3` (3-phase), `VDC`, `THY`, `ACTRL`, `COMP`, `VSEN`, `THD`, `Inductor`, `Resistor` |
| `triac-thyristor-ac-controller.psimsch` | 26.0 | `VSIN`, `TRIAC`, `THY`, `VTRI`, `Resistor` |
| `dc-rc-power-analysis-w2.psimsch` | 26.0 | `VDC`, `Capacitor`, `Resistor`, `RMS`, `Wattmeter` |
| `three-phase-ac-sources-intro-w2.psimsch` | 26.0 | `VSIN`, `VSIN3` (3-phase) |

## 02 - İnvertörler ve PWM Kontrol (`02-inverters-and-pwm/`)

| Dosya | PSIM Sürümü | Başlıca Bloklar / Elemanlar |
| --- | :---: | --- |
| `single-phase-dc-ac-inverter-dual-loop-pi.psimsch` | 26.0 | `VDC`, `VSIN`, `VTRI`, `SUM2`, `SUM2P`, `PI`, `COMP`, `NOTGATE`, `VSEN`, `ISEN`, `PWM` |
| `single-phase-spwm-inverter-w8-2.psimsch` | 26.0 | `VDC`, `VSIN`, `VTRI`, `MOSFET`, `COMP`, `NOTGATE`, `Inductor`, `Resistor` |
| `pwm-inverter-w8-1.psimsch` | 26.0 | `VDC`, `VTRI`, `COMP6`, `COMP7`, `COMP8` |
| `pwm-inverter-w8-3.psimsch` | 26.0 | `VDC`, `VTRI`, `COMP3`, `COMP4`, `COMP5` |
| `three-phase-inverter-dq-control-w5.psimsch` | 26.0 | `VDC`, `VSIN3` (3-phase), `VTRI`, `dqo-abc`, `PI`, `SUM2`, `COMP`, `NOTGATE`, `VSEN`, `ISEN` |
| `three-phase-inverter-pq-control-w9.psimsch` | 26.0 | `VDC`, `VSIN3` (3-phase), `RL3`, `VTRI`, `dqo-abc`, `PI`, `SUM2`, `SUM2P`, `MULT`, `DIVD`, `COMP`, `NOTGATE`, `VSEN`, `ISEN` |
| `three-phase-inverter-pq-control-w9-final.psimsch` | 26.0 | `VDC`, `VSIN3` (3-phase), `RL3`, `VTRI`, `dqo-abc`, `PI`, `SUM2`, `SUM2P`, `MULT`, `DIVD`, `COMP`, `NOTGATE`, `VSEN`, `ISEN` |

## 03 - Şebeke Senkronizasyonu ve PLL (`03-grid-synchronization-pll/`)

| Dosya | PSIM Sürümü | Başlıca Bloklar / Elemanlar |
| --- | :---: | --- |
| `single-phase-pll.psimsch` | 11.1.3 | `VSIN`, `VSEN`, `MOSFET`, `DIODE`, `Inductor`, `Capacitor`, `Resistor`, `RMS` |

## 04 - Haftalık Laboratuvar Simülasyonları (`04-weekly-lab-simulations/`)

| Dosya | PSIM Sürümü | Başlıca Bloklar / Elemanlar |
| --- | :---: | --- |
| `week-1-2-thyristor-circuits.psimsch` | 9.1.4 | `VSIN`, `VDC`, `THY`, `COMP`, `VSEN`, `RL`, `Inductor`, `Capacitor`, `Resistor` |
| `week-2-diode-thyristor-rectifiers.psimsch` | 9.1.4 | `VSIN`, `VSIN3`, `VDC`, `DIODE`, `DIODE1`, `THY`, `COMP`, `VSEN`, `RL`, `Inductor`, `Resistor` |
| `week-3-controlled-rectifiers-pi.psimsch` | 9.1.4 | `VSIN`, `VSIN3`, `VDC`, `THY`, `PI`, `SUM2`, `COMP`, `VSEN`, `RL`, `Inductor`, `Capacitor` |
| `week-4-three-phase-igbt-inverter.psimsch` | 9.1.4 | `VSIN3`, `VDC_GND`, `IGBT`, `VTRI`, `PI`, `SUM2`, `COMP`, `VSEN`, `ISEN`, `RL`, `Inductor`, `Resistor` |
| `week-5-mosfet-converter-pi.psimsch` | 9.1.4 | `VSIN`, `VDC`, `MOSFET`, `DIODE`, `DIODE1`, `VTRI`, `PI`, `SUM2`, `COMP`, `VSEN`, `ISEN`, `RL`, `Inductor` |
| `week-6-three-phase-thyristor-report.psimsch` | 9.1.4 | `VSIN3`, `VDC`, `THY`, `COMP`, `VSEN`, `RL`, `Resistor` |
| `week-8-mosfet-pwm-pi.psimsch` | 9.1.4 | `VSIN`, `VDC`, `MOSFET`, `DIODE`, `VTRI`, `PI`, `SUM2`, `COMP`, `VSEN`, `RL`, `Inductor`, `Capacitor`, `Resistor` |
| `week-9-mosfet-dual-loop-pi.psimsch` | 9.1.4 | `VSIN`, `VDC`, `MOSFET`, `DIODE`, `VTRI`, `PI`, `SUM2`, `SUM2P`, `COMP`, `VSEN`, `ISEN`, `RL` |

## Kullanım

1. İlgili `.psimsch` dosyasını **Altair PSIM** (tercihen **26.0** veya üzeri; eski dosyalar **9.1.4** / **11.1.3** ile de açılabilir) üzerinde açın.
2. Simülasyonu çalıştırarak dalga şekillerini **Simview** ekranında inceleyin.
3. Simülasyon çıktı dosyaları (`*.smv`), netlist çıktıları (`*.cct`) ve otomatik yedek dosyaları (`.bak`, `*$*$.psimsch`, `*(backup)*.psimsch`) depo boyutunu gereksiz büyütmemek için `.gitignore` ile hariç tutulmuştur.
