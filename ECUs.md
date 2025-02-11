Generated using the following sweeping scan:

```swift
import Foundation

func scanForECUs() {
  print("""
ATSH6F1
ATFCSH6F1
""")
  for ecu in 1...255 {
    let ecuAsHex = String(format: "%02X", ecu)
    print("""
ATCEA\(ecuAsHex)
ATCRA6\(ecuAsHex)
ATFCSD\(ecuAsHex)300000
ATFCSM1
22F150
""")
  }
}

scanForECUs()
```


```
01
06
0D
10
18
19
29
2C
30
40: 22F190 return VIN
43
44
56
5D
60
61
63
67
78
86
F0
```

## ECU names

ECU | ECU (dec) | ECU name
-- | -- | --
01 | 1 | Airbag
06 | 6 | Transmission service
0D | 13 | Tailgate Remote Control Module
10 | 16 | Central Gateway Module
18 | 24 | Electronic Transmission Control
19 | 25 | Steering Wheel Module Front
29 | 41 | Dynamic Stability Control
2C | 44 | Parking Maneuver Assistant
30 | 48 | Electric Power Steering
40 | 64 | Body Domain Controller
43 | 67 | Main Light Module Left
44 | 68 | Main Light Module Right
56 | 86 | Vehicle Data
5D | 93 | Camera Driver Assistance System
60 | 96 | Instrument Cluster/Combination Meter
61 | 97 | Emergency Call
63 | 99 | Head unit
67 | 103 | Central Control Unit
78 | 120 | Integrated Heating and Air Conditioning Automatic
86 | 134

Raw responses:

```
601F10662F1500F16EA
606F10662F1500F1D00
60DF10662F1500F21A0
610F10662F1500F1310
618F10662F1500F1C80
619F10662F1500F2190
629F10662F1500F1970
62CF10662F1500F1B60
630F10662F1500F1980
640F10662F1500F19C0
643F10662F1500F1E28
644F10662F1500F1E38
656F10662F1500F1CF0
65DF10662F1500F1840
660F10662F1500F163A
661F10662F1500F20C0
663F10662F1500F2330
667F10662F1500F2290
678F10662F1500F1C70
686F10662F1500F163A
6F0F1037F2211
```