Tricky issues when building any serious application with Bluez:

* Discovery is really hard
* Determining whether a peripheral or central connected....and whether it is for you!
* A read characteristic is followed by a PropertyChanged
* The read/write options are not what you expect especially making peripherhal (e.g. Flags don't appear, are ignored)
* blocking version async calls, making agents work
* startNotify and attribute caching
* dbus object lifecycle with bonded and non-bonded devices
* when multiple applications do BLE at the same time
* being a peripheral and central at the same time gives problems
* don't add the CCCD when you make your own notifiable characteristic
* doing a notification means a broadcast to all centrals, you cannot notify a specific central
* 

