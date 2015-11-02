To communicate over SPI, the Pi sends the following 4 byte words over the communication channel, in this specific order.

---

0x7FFFFFFE - start word

user latitude (int32 signed), float is multiplied by 131072 and rounded

user longitude (int32 signed), float is multiplied by 131072 and rounded

target right ascension (int32 signed), float is multiplied by 131072 and rounded

target declination (int32 signed), float is multiplied by 131072 and rounded

J2000 date (int32 signed), float is multiplied by 131072 and rounded

J2000 hour (int32 signed), float is multiplied by 131072 and rounded

0x7FFFFFFF - end word