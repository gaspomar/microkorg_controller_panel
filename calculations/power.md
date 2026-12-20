# Teljesítmény-igények
## LED-ek
- 34*((5-2)/470)*5 = __1.08 W__
- 5 V-os oldal
## LED driverek
- elhanyagolható
## Gombok
- beépített pull-up/pull-down -> 30-50kOhm
- 3.3/30000 = 110 uA / gomb
- egyszerre max 3 aktív => __0.3 mA__
- 3.3 V-os oldal
## Potik
- 10k
- 32*(3.3/10000) = __10.6 mA__
- 3.3 V-os oldal
## MCU
- worst case: __55mA__