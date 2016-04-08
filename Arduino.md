### Arduino Server Details

The arduino is currently set to toggle 3 different power out plugs.  Each of these is considered a different device and is controlled with a different path.

The path is formatted like so:
```
ip_address/arduino/device_num/status
```
device_num: 1..3  
status: on/off

Example to turn device number 1 on:
```
http://192.168.1.5/arduino/1/on
```


### Resources

***

My comparison doc: https://docs.google.com/spreadsheets/d/1zISLEDiecgLLKRbkLqFkXFNZM5NrOvZ3HDUhztG6IeU/edit?usp=sharing
____________________________________________________________________________________________________________________

arduino home automation switchboard: https://www.youtube.com/watch?v=QLMOlJYssms

EtherTen: arduino with onboard ethernet, power over ethernet: http://www.freetronics.com.au/products/etherten#.Vqur-SorLs0

arduino controlled relay: http://www.instructables.com/id/Arduino-Controlled-Relay-Box/

various arduino home automation projects: http://www.makeuseof.com/tag/arduino-project-ideas-automated-home/