Due to the relative complexity and the time-scale of real input data, unit tests have been implemented with [CppUTest](http://cpputest.github.io/) in https://github.com/matthias-bs/BresserWeatherSensorReceiver/tree/main/test.

There are two sets of tests:
1. [TestRainGauge.cpp](https://github.com/matthias-bs/BresserWeatherSensorReceiver/blob/main/test/src/TestRainGauge.cpp) - artificial test data; separate tests for each function, considering corner cases
2. [TestRainGaugeReal.cpp](https://github.com/matthias-bs/BresserWeatherSensorReceiver/blob/main/test/src/TestRainGaugeReal.cpp) - generated from real-world data ([Pottery Fields rain gauge rainfall data - 12/06/2013 - 21/02/2016](https://ckan.publishing.service.gov.uk/dataset/pottery-fields-rain-gauge-rainfall-data/resource/ce3959c6-af35-429e-b13c-f3d8a3ec9f38)) with [raindata2test.pl](https://github.com/matthias-bs/BresserWeatherSensorReceiver/blob/main/test/raindata2test.pl); all functions combined

In addition to the test results, the test coverage (line coverage) is provided.

While the actual implementation- and testing-cycle has been done locally, the unit tests are now also implemented as [CppUTest.yml](https://github.com/matthias-bs/BresserWeatherSensorReceiver/blob/main/.github/workflows/CppUTest.yml) GitHub workflow with GitHub Actions.

Unfortunately, this does not work correctly yet - see [Fix CppUTest for RainGauge #27](https://github.com/matthias-bs/BresserWeatherSensorReceiver/issues/27).

The coverage report is exported to https://coveralls.io/github/matthias-bs/BresserWeatherSensorReceiver using the [Coveralls GitHub Action](
https://github.com/marketplace/actions/coveralls-github-action).