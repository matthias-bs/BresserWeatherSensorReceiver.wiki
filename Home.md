# Welcome to the BresserWeatherSensorReceiver wiki!

## Adding Support of multiple Sensors

e.g. Weather Sensor and Soil Moisture Sensor

Option for skipping unwanted sensors (e.g. neighbours') - currently messages are received and decoded regardless of type or ID of sensor!

3 Different solutions are considered:

### Solution 1
* decode radio messages in order as received
* save decoded data into temporary buffer
* copy data into final structure

**Pros:**

* easy to implement
* clean code structure

**Cons:**

* memory wasted for temporary buffer
* time for copying data

### Solution 2
* handle radio messages in predefined order
* save decoded data into final structure

**Pros:**

* easy to implement
* clean code structure
* efficient memory utilization

**Cons:**

* inefficient usage of CPU time waiting for desired message

### Solution 3
* decode radio messages in order as received
* save decoded data into final buffer in reception order; check for data already received (either complete or incomplete)
* map data buffer (order of reception) to predefined order or search for desired sensor ID/type for presentation

**Pros:**

* efficient memory utilization
* efficient usage of CPU time

**Cons:**

* somewhat difficult to implement
* potentially fuzzy code structure

### Update: Solution #3 has been implemented and the code does not look too bad, IMHO!

## Implementing Rain Gauge Statistics

Currently, the rain gauge value is provided as-is, 0...9999 mm for the "5-in-1" protocol, 0...19999 for the "6-in-1" protocol. When an overflow occurred in the former, my main customer (Dad!) thought he had found a bug! (Whaaat?)

To get an idea of which range of values can be expected in specific time, I had a look at [Wikipedia's list of weather records](https://en.wikipedia.org/wiki/List_of_weather_records#Rain).