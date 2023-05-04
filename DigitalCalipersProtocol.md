The used [calipers](https://aliexpress.ru/item/1005001733173177.html?spm=a2g2w.orderdetail.0.0.27464aa6vKfKtE&sku_id=12000017383900795)  

The data contain 24 bits and transfered in LSB order  
Binary value represents mm/1000 value (in mm mode)  
```
xxxx xxxx xxxx xxxx xxxx S??U

x - value bits
    - mm 1/100
    - in 5/10000
S - sign (0 -, 1 +)
U - units (1 mm, 0 inch)
? - unknown
```

Pay attention: [LevelShifter](LevelShifter) invert signals.

![DataTransfer](img/CalipersProtocol/00_DataTransfer.png)
![24BitsTransfer](img/CalipersProtocol/01_24BitsTransfer.png)
![24BitsTransfer 2](img/CalipersProtocol/02_24BitsTransfer.png)
![4BitsTransfer](img/CalipersProtocol/03_4BitsTransfer.png)
![OneBitTransfer](img/CalipersProtocol/04_OneBitTransfer.png)
![ClockPulsDelay](img/CalipersProtocol/05_ClockPulsDelay.png)
![ClockPulsWidth](img/CalipersProtocol/06_ClockPulsWidth.png)
![DataPulsWidth](img/CalipersProtocol/07_DataPulsWidth.png)
