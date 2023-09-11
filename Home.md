# Welcome to the BresserWeatherSensorReceiver wiki!




  

## Testing Rain Gauge Statistics

Due to the relative complexity and the time-scale of real input data, unit tests have been implemented with [CppUTest](http://cpputest.github.io/) in https://github.com/matthias-bs/BresserWeatherSensorReceiver/tree/main/test.

There are two sets of tests:
1. [TestRainGauge.cpp](https://github.com/matthias-bs/BresserWeatherSensorReceiver/blob/main/test/src/TestRainGauge.cpp) - artificial test data; separate tests for each function, considering corner cases
2. [TestRainGaugeReal.cpp](https://github.com/matthias-bs/BresserWeatherSensorReceiver/blob/main/test/src/TestRainGaugeReal.cpp) - generated from real-world data ([Pottery Fields rain gauge rainfall data - 12/06/2013 - 21/02/2016](https://ckan.publishing.service.gov.uk/dataset/pottery-fields-rain-gauge-rainfall-data/resource/ce3959c6-af35-429e-b13c-f3d8a3ec9f38)) with [raindata2test.pl](https://github.com/matthias-bs/BresserWeatherSensorReceiver/blob/main/test/raindata2test.pl); all functions combined

In addition to the test results, the test coverage (line coverage) is provided.

While the actual implementation- and testing-cycle has been done locally, the unit tests are now also implemented as [CppUTest.yml](https://github.com/matthias-bs/BresserWeatherSensorReceiver/blob/main/.github/workflows/CppUTest.yml) GitHub workflow with GitHub Actions.

The coverage report is exported to https://coveralls.io/github/matthias-bs/BresserWeatherSensorReceiver using the [Coveralls GitHub Action](
https://github.com/marketplace/actions/coveralls-github-action).

## Lightning Forecast and Detection

### Lightning Sensors

In need of a lightning sensor? Stay tuned: https://github.com/merbanan/rtl_433/issues/2140 and [#10 Bresser Lightning Sensor](https://github.com/matthias-bs/BresserWeatherSensorReceiver/issues/10)

Another solution (wired connection to the base station):

* I²C: https://www.dfrobot.com/product-1828.html

or

* I²C/SPI: https://github.com/sparkfun/SparkFun_AS3935_Lightning_Detector / https://github.com/sparkfun/SparkFun_AS3935_Lightning_Detector_Arduino_Library

Check out the [AS3935 Workbook](https://sites.google.com/view/as3935workbook/) by Michael Gasperi!

Some awesome lightning detectors: http://techlib.com/electronics/lightning.html

Magazine articles regarding the AS3935

* Heise online: [Bauprojekt: Blitzsensor mit Raspberry Pi basteln](https://www.heise.de/ratgeber/Bauprojekt-Blitzsensor-mit-Raspberry-Pi-basteln-9199161.html) (in German, subsription required)
* Heise online: [Donnerwetter 2.0 – Gewitterwarnungen mit MQTT und Twitter](https://www.heise.de/blog/Wetter-2-0-3312871.html) (in German)

### Sensor Testbench / Lightning Emulation

No lightning when you need it? Then a lightning tester comes into play.

1. [Demo Kit for AS3935](https://www.sciosense.com/products/wireless-sensor-nodes/demo-kit-for-as3935/)

   The documentation is really good, but many discontinued components are used and the price (for a hobbyist) is a little too much. Most of the components can easily be substituted, but I could not find a matching replacement for the [AMS AS1101](https://ams-osram.com/products/interfaces/led-drivers/ams-as1104-led-driver-ic) LED driver.

2. [Playing With Fusion Digital Lightning Sensor Tester Arduino Shield for AS3935](https://www.playingwithfusion.com/productview.php?pdid=55)

   The hardware is affordable, but shipping from the US to Europe costs a small fortune. No schematic is provided, so there is no chance for DIY. There seem to be many similarities to the AMS Demo Kit, but I could not find a matching IC for the LED driver. 

3. Finally see section [AS3935 Lightning Generator](https://sites.google.com/view/as3935workbook/#h.5x43kh1ifn4o) in Michael Gasperi's [AS3935 Workbook](https://sites.google.com/view/as3935workbook/)

   This circuit uses standard components and is simple enough for DIY. The downside is that it is not exactly calibrated to trigger the sensor's lightning distance detection levels.

1\) and 2) use a LED driver for the oscillator circuit. The rough requirements for a substitute are:
* Supply voltage: 5 V (or better 3.3 V)
* Current control via control voltage or via PWM with a frequency significantly higher than the oscillator frequency (500 kHz)
* LED current >= 35  mA
* Linear current source preferred (no switching voltage converter)

### Bresser Lightning Sensor

From [merbanan/rtl_433/issues/2140#issuecomment-1238470766](https://github.com/merbanan/rtl_433/issues/2140#issuecomment-1238470766):

Some information on the [FCC website](https://www.fcc.gov/oet/ea/fccid)

* Enter>> Grantee code 2ALZ7 .. press Search
* Should present CCL Electronics Ltd - Products
* Lightning Detector is under 2ALZ7-3129A2103
* Under column named Display Exhibits click on Detail ... select ok
* View Attachment of your choice


### More about Lightning

[WeatherBug Lightning Strike Map](https://www.weatherbug.com/alerts/spark/)

[ESA: First data from Europe’s Lightning Imager](https://www.esa.int/ESA_Multimedia/Videos/2023/07/First_data_from_Europe_s_Lightning_Imager)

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