### Protocol
The used [calipers](https://aliexpress.ru/item/1005001733173177.html?spm=a2g2w.orderdetail.0.0.27464aa6vKfKtE&sku_id=12000017383900795)  

The data contain 24 bits and transfered in LSB order  
```
xxxx xxxx xxxx xxxx xxxx S??U

x - value bits
    - mm 1/100
    - in 5/10000
S - sign (0 -, 1 +)
U - units (0 inch, 1 mm)
? - unknown
```

Pay attention: [LevelShifter](LevelShifter) **invert** signals.

```
0010 1011 0000 0000 0000 1000 (LSB at left) =  0b(0001)00000000000011010100 = -2.12mm
```
![Calipers bits mm](img/CalipersProtocol/00_Calipers_bits_mm.png)

```
1110 0101 0000 0000 0000 1001 (LSB at left) = 0b(1001)000000000000101001(1) = -0.0835"
```
the lowest bit is 0.0005"
![Calipers bits inch](img/CalipersProtocol/00_Calipers_bits_inc.png)

### Signals timings

![DataTransfer](img/CalipersProtocol/00_DataTransfer.png)
![24BitsTransfer](img/CalipersProtocol/01_24BitsTransfer.png)
![24BitsTransfer 2](img/CalipersProtocol/02_24BitsTransfer.png)
![4BitsTransfer](img/CalipersProtocol/03_4BitsTransfer.png)
![OneBitTransfer](img/CalipersProtocol/04_OneBitTransfer.png)
![ClockPulsDelay](img/CalipersProtocol/05_ClockPulsDelay.png)
![ClockPulsWidth](img/CalipersProtocol/06_ClockPulsWidth.png)
![DataPulsWidth](img/CalipersProtocol/07_DataPulsWidth.png)
