Tricky issues when building any serious application with Bluez:

## Discovering devices
Discovery is one of the most complex things in Bluez. This is ironic because this complexity is caused by the mapping to DBus rather the discovery itself. When you call 'StartDiscovery' the following happens:

* when an advertising packet is found, Bluez checks if the device is already present on the DBus
* if it is not present yet, the object is created on the DBus and an InterfaceAdded signal is sent which contains all the properties known about that device at this point
* if the device is already present, e.g. because it is bonded or because it was already created, Bluez sends a PropertyChanged signal.
* when the advertising stops, Bluez will remove the device from the DBus after 30 seconds.

Ok, that may seem not so bad; just listen to InterfaceAdded and PropertiesChanged signals and we are done, right? WRONG!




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

