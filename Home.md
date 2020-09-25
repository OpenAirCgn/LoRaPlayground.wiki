# Existing Libraries and Ports

## Semtech

* Semtech's "official" library seems to be [LoRaMac-node](https://github.com/Lora-net/LoRaMac-node). This library is documented [here](http://stackforce.github.io/LoRaMac-doc/). This is less of a driver and more a LoRaWan Operating System
* Semtech [Arduino port](https://github.com/arduino-libraries/LoraNodeShield/) contains and older version of the Semtech library, ported to Arduino.
* Semtech's [SX1276 home](https://www.semtech.com/products/wireless-rf/lora-transceivers/sx1276) which is likely the module the [HopeRF Hope95w]() is based on.
* Semtech's [canonical firmware](https://semtech.my.salesforce.com/sfc/p/E0000000JelG/a/2R000000HSkA/GOrVJRCmwWKqYiJTpa0hN2j7T2RdA0Tlo_T6mHiZbc8) released via the SX1276 home. (which is 4.1.0 when 4.4.4. has been released on github)

## LMIC

LMIC is "LoRaWAN MAC in C", abandonware by IBM. Some mirrors:

* [ESP8266 and Arduino (Atmega 328) port](https://github.com/things4u/LoRa-LMIC-1.51) v1.51
* solidly documented [Ardunio port](https://github.com/matthijskooijman/arduino-lmic) v1.5...
* [mirror](https://github.com/mcci-catena/ibm-lmic) of (probably) v.1.6...
* [Archive.org](https://web.archive.org/web/20161130180441/http://www.research.ibm.com/labs/zurich/ics/lrsc/lmic.html) mirror of the final version of the lmic website, including nonsense Forrester estimates about 22 *billion* devices in 2020 blabla. (2016-11-30)

## Weirdos
* [Adafruit Python](https://github.com/adafruit/Adafruit_CircuitPython_RFM9x/blob/master/adafruit_rfm9x.py)
* [node.js](https://github.com/sandeepmistry/node-sx127x)

# Further Reading

* [Semtech's SX1276-7-8-9 datasheet](https://semtech.my.salesforce.com/sfc/p/E0000000JelG/a/2R0000001Rbr/6EfVZUorrpoKFfvaF_Fkpgp5kzjiNyiAbqcpqh9qSjE) and [Errata](https://semtech.my.salesforce.com/sfc/p/E0000000JelG/a/2R000000HSPv/sqi9xX0gs6hgzl2LoPwCK0TS9GDPlMwsXmcNzJCMHjw)
* HopeRF's [RFM95W page](http://www.hoperf.com/modules/lora/RFM95.html) which is apparently a rebadged SX1276. 
* [RFM95W datasheet](http://www.hoperf.com/data/upload/portal/20190801/RFM95W-V2.0.pdf)
* [LoRaWAN Specification](https://lora-alliance.org/resource-hub/lorawanr-specification-v103)
