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