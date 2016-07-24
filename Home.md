# Welcome to the ads1x15 wiki!
This is the wiki of ads1x15 software. These drivers are part of the software developed within the H2020 Newton Project, funded by the European Union with grant n. 688503.  This software is written in JavaScript and is based on a previous Python implementation by K. Townsend. It is in its early development stage and is currently still under test. For more information concerning Newton Project you may refer to the project web page (<http://newtonproject.eu>) or to the page maintained by me at San Pablo University in Madrid (<http://newton.eps.uspceu.es>).

***
## APIs documentation
Before using this software don't forget to read first the information provided in the *README.md* file and to have a look to the coding examples in the `/test`folder.

###  Class constructor: ADS1X15(address, ic, debug)
1. `address`: the address of the I2C device.
2. `ic`: the target ADC (either `ADS1015`or `ADS1115`)
3. `debug`: switch used to generate traces in `debug`mode

### readADCSingleEnded(channel, pga, sps)
1. `channel`: the device channel
2. `pga`: the programmable gain of the ADC
3. `sps`: the number of samples per second


Gets a single-ended ADC reading from the specified channel in mV. The `pga` must be given in mV. Refer to the IC datasheet for the supported values.

### readADCDifferential(chP, chN, pga, sps)
1. `chP`: the positive channel
2. `chN`: the negative channel
3. `pga`: the programmable gain of the ADC
4. `sps`: the number of samples per second


Gets a differential ADC reading from channels `chP` and `chN` in mV. The `pga` must be given in mV. Refer to the IC datasheet for the supported values.

### readADCDifferential03(pga, sps)
Gets a differential ADC reading from channels 0 and 3 in mV. Pseudo-method implemented calling `readADCDifferential()` with `chP=0`and `chN=3`.

### readADCDifferential13(pga, sps)
Gets a differential ADC reading from channels 1 and 3 in mV. Pseudo-method implemented calling `readADCDifferential()` with `chP=1`and `chN=3`.


### readADCDifferential23(pga, sps)
Gets a differential ADC reading from channels 2 and 3 in mV. Pseudo-method implemented calling `readADCDifferential()` with `chP=2`and `chN=3`.


### startContinuousConversion(channel, pga, sps)
1. `channel`: the device channel
2. `pga`: the programmable gain of the ADC
3. `sps`: the number of samples per second


Starts the continuous conversion mode and returns the first ADC reading in mV from the specified channel. The `pga` must be given in mV. Refer to the IC datasheet for the supported values.

### startContinuousDifferentialConversion(chP, chN, pga, sps)
1. `chP`: the positive channel
2. `chN`: the negative channel
3. `pga`: the programmable gain of the ADC
4. `sps`: the number of samples per second


Starts the continuous differential conversion mode and returns the first ADC reading in mV as the difference from the specified channels. The `pga` must be given in mV. Refer to the IC datasheet for the supported values.


### stopContinuousConversion()
Stops the ADC's conversions when in continuous mode and resets the configuration to its default value.


### getLastConversionResults()
Returns the last ADC conversion result in mV.


### startSingleEndedComparator(channel, thresholdHigh, thresholdLow, pga, sps, activeLow, traditionalMode, latching, numReadings)
1. `channel`: the device channel
2. `thresholdHigh`:
3. `thresholdLow`:
4. `pga`: the programmable gain of the ADC
5. `sps`: the number of samples per second
6. `activeLow`:
7. `tradionalMode`:
8. `latching`:
9. `numReadings`:

Starts the comparator mode on the specified channel. The supported modes are: 

* Traditional
* Window
* Latching