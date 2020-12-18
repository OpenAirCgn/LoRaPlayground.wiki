# Existing Libraries and Ports

## Semtech

* Semtech's "official" library seems to be [LoRaMac-node](https://github.com/Lora-net/LoRaMac-node). This library is documented [here](http://stackforce.github.io/LoRaMac-doc/). This is less of a driver and more a LoRaWan Operating System
* Semtech [Arduino port](https://github.com/arduino-libraries/LoraNodeShield/) contains and older version of the Semtech library, ported to Arduino.
* Semtech's [SX1276 home](https://www.semtech.com/products/wireless-rf/lora-transceivers/sx1276) which is likely the module the [HopeRF Hope95w]() is based on.
* Semtech's [canonical firmware](https://semtech.my.salesforce.com/sfc/p/E0000000JelG/a/2R000000HSkA/GOrVJRCmwWKqYiJTpa0hN2j7T2RdA0Tlo_T6mHiZbc8) released via the SX1276 home. (which is 4.1.0 when 4.4.4. has been released on github)

## LMIC

LMIC is "LoRaWAN MAC in C", abandonware by IBM. Some mirrors:

* [ESP8266 and Arduino (Atmega 328) port](https://github.com/things4u/LoRa-LMIC-1.51) v1.51
* Matthijs Kooijman's solidly documented [Ardunio port](https://github.com/matthijskooijman/arduino-lmic) v1.5... (deprecated)
* MCCI Catena's [further development](https://github.com/mcci-catena/arduino-lmic) of Kooijman's port, far off from last published LMIC
* [mirror](https://github.com/mcci-catena/ibm-lmic) of (probably) v.1.6...
* [Archive.org](https://web.archive.org/web/20161130180441/http://www.research.ibm.com/labs/zurich/ics/lrsc/lmic.html) mirror of the final version of the lmic website, including nonsense Forrester estimates about 22 *billion* devices in 2020 blabla. (2016-11-30)

## Weirdos
* [Radiohead](http://airspayce.com/mikem/arduino/RadioHead/) Hard to google library for general purpose radio stuff (including drivers for SX127x/RFM95 ... no repo unfortunately
* [Adafruit Python](https://github.com/adafruit/Adafruit_CircuitPython_RFM9x/blob/master/adafruit_rfm9x.py)
* [node.js](https://github.com/sandeepmistry/node-sx127x)
* [application layer only implementation](https://github.com/lobaro/util-lorawan-packets)

# Further Reading

* [Semtech's SX1276-7-8-9 datasheet](https://semtech.my.salesforce.com/sfc/p/E0000000JelG/a/2R0000001Rbr/6EfVZUorrpoKFfvaF_Fkpgp5kzjiNyiAbqcpqh9qSjE) ([mirror](https://github.com/OpenAirCgn/LoRaPlayground/blob/master/library/DS_SX1276-7-8-9_W_APP_V7.pdf)) and [Errata](https://semtech.my.salesforce.com/sfc/p/E0000000JelG/a/2R000000HSPv/sqi9xX0gs6hgzl2LoPwCK0TS9GDPlMwsXmcNzJCMHjw) ([mirror](https://github.com/OpenAirCgn/LoRaPlayground/blob/master/library/SX1276_77_8_ErrataNote_1.1_STD.pdf))
* HopeRF's [RFM95W page](http://www.hoperf.com/modules/lora/RFM95.html) which is apparently a rebadged SX1276. Home of the [RFM95W datasheet](http://www.hoperf.com/data/upload/portal/20190801/RFM95W-V2.0.pdf) ([mirror](https://github.com/OpenAirCgn/LoRaPlayground/blob/master/library/RFM95W-V2.0.pdf))
* [LoRaWAN Specification](https://lora-alliance.org/resource-hub/lorawanr-specification-v103) ([mirror](https://github.com/OpenAirCgn/LoRaPlayground/blob/master/library/lorawan1.0.3.pdf)) 
* A decent [technical introduction](https://www.link-labs.com/blog/what-is-lora) to LoRa, making it clear that LoRa and LoRaWAN are two distinct things ...
* Mirror of  Semtech's ["AN1200.22 LoRa™ Modulation Basics"](https://github.com/OpenAirCgn/LoRaPlayground/blob/master/library/an1200.22.pdf) application note.
* The (main?) patent [US7791415 "Fractional-N-Synthesized Chirp Generator"](https://patents.google.com/patent/) ([mirror](https://github.com/OpenAirCgn/LoRaPlayground/blob/master/library/US7791415.pdf)) for LoRa physical layer chirps, see als European Patent [EP20130154071f "Low Power Long Range Tranmitter](https://worldwide.espacenet.com/patent/search/family/047720329/publication/EP2763321A1?q=pn%3DEP2763321A1) ( [mirror](https://github.com/OpenAirCgn/LoRaPlayground/blob/master/library/EP2763321A1_Original_document_20200927104022.pdf) )
* ["Reverse Engineering the LoRa PHY"](https://github.com/OpenAirCgn/LoRaPlayground/blob/master/library/pocorgtfo13.pdf) by Matt Knight from the _International Journal of Proof-of-Concept or Get The Fuck Out_ vol 0x13, p.48ff probably the most in depth technical explanation. [Slides](https://github.com/matt-knight/research/blob/master/2016_05_20_jailbreak/Reversing-Lora-Knight.pdf) for a corresponding [talk](https://media.ccc.de/v/33c3-7945-decoding_the_lora_phy).