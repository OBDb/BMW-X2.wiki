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