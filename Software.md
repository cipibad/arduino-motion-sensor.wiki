The software has the following parameters:
- light sensor threshold (if the ambient light intensity is higher that the threshold, don't trigger the light on)
- PIR sensor threshold (if the amount on motion detected is lower that the threshold, don't trigger the light on) (not sure if this can be software or is hardware only)
- light on timer(how many seconds to keep the light on after motion detected with low ambient light)

Light control algorithm(v1):
```
while (true) {
  if lightIsOn() {
    if timer > 0 {
      timer--
    } else { // timeout
      turnLightOff()
    }
  } else { // lightIsOff
    if (motionDetected() and ambientLightIsLow())
    {
      initializeTimer()
      turnLightOn()
    }
  }
}
```
Light control and configMode algorithms(v2):

In version 2 there are two modes to run the software: normalMode and configurationMode.
The run mode is selected based on a NVM flag read during setup() mode.
The flag can be set during normal mode and it will restart the module in configurationMode for a limited period of time (5 min).

Light control and config switch algorithm(v2):
```
setup(){
  readTheThreeParametersFromNVM()
}
while (true) {
  if switchIsOn() {
    enableConfigMode()
    sleep10Seconds()
    restart()
  }

  if lightIsOn() {
    if timer > 0 {
      timer--
    } else { // timeout
      turnLightOff()
    }
  } else { // lightIsOff
    if (motionDetected() and ambientLightIsLow())
    {
      initializeTimer()
      turnLightOn()
    }
  }
}
```

Configuration algorithm(v2):
```
 disableConfigMode();
 start5MinutesTimer();
 enableWifiApMode();
 enableHttpServer();
 // show the current parameter values
 // save the new values if save button is pressed
 // restart if restart button is pressed
```

