# Welcome to the BresserWeatherSensorReceiver wiki!

## Adding Support of multiple Sensors

e.g. Weather Sensor and Soil Moisture Sensor

3 Different solutions are considered:

### Solution 1
* decode radio messages in order as received
* save decoded data into temporary buffer
* copy data into final structure

Pros:

    * easy to implement
    * clean code structure

Cons:

    * memory wasted for temporary buffer
    * time for copying data
