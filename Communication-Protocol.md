To communicate over SPI, the Pi sends the following 4 byte words over the communication channel, in this specific order.

---

0x7FFFFFFE - start word

target altitude \[ALT\] (int32 signed), float is multiplied by 131072 and rounded (mapped from 0..360 instead of -180..180, where 0 would be -180 and 360 would be 180 degrees)

target azimuth \[AZ\] (int32 signed), float is multiplied by 131072 and rounded

0x7FFFFFFF - end word