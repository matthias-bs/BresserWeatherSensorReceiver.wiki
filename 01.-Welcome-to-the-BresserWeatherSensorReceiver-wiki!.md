


## Radio Transceiver Range

Transmission range depends on many factors. In some cases the range on the original equipment (outdoor sensor and weather station/display) cannot be achieved with a home-made receiver.

In [Issue #14 - Calibrate from CC1101?](https://github.com/matthias-bs/BresserWeatherSensorReceiver/issues/14), it was suggested to provide a means to calibrate the CC1101 transceiver's frequency offset.

Sometimes it helps to move the receiver a few centimeters to a different position or to change the antenna's orientation. You can also try a different type of antenna - wire antenna vs. helical coil antenna. Unfortunately there does not seem to be a CC1101 board with a proper antenna connector.

The YouTube video [#182 ESP32 Lora Boards: What you need to know before you buy (incl. Antenna knowledge)](https://www.youtube.com/watch?v=CJNq2I_PDHQ) by Andreas Spiess also suggests that some antennas out there are not as good as you could hope for...

I also noticed that radiated emissions from other electronic devices (PC, other microcontroller boards, ...) near the receiver had significant influence on signal quality. I even noticed that the power supply had some influence (USB power from my notebook was bad, USB power from my desktop PC or wall adapter was fine).

BUT - I got almost rock solid reception when I changed to the [Adafruit RFM95W LoRa Radio Transceiver Breakout](https://www.adafruit.com/product/3072) with a proper antenna ([Delock LoRa 868 MHz Antenna SMA plug 3 dBi omnidirectional with tilt joint black](https://www.delock.de/produkt/89769/merkmale.html?setLanguage=en) in my case). I don't know if this is due to better chip design, better PCB design or just the antenna.

## ESP32 Logging

See
* https://thingpulse.com/esp32-logging/
* https://www.mischianti.org/2020/09/20/esp32-manage-multiple-serial-and-logging-for-debugging-3/

(With workaround for ESP8266; see https://github.com/matthias-bs/BresserWeatherSensorReceiver/blob/development/src/WeatherSensorCfg.h)

## Resources

Löffler, Hans: Meteorologische Bodenmesstechnik (vormals:
Instrumentenkunde). Offenbach am Main: Leitfaden für die Ausbildung im
Deutschen Wetterdienst Nr. 6, Selbstverlag des Deutschen Wetterdienstes,
2012 ([Link](https://www.dwd.de/DE/leistungen/pbfb_verlag_leitfaeden/pdf_einzelbaende/leitfaden6_pdf.pdf)) 

(Everything you **ever** wanted to know about ground-based weather sensors - and much more! - in German)