Tricky issues when building any serious application with Bluez:

* Discovery is really hard
* Determining whether a peripheral or central connected....and whether it is for you!
* A read charaacteristic is followed by a PropertyChanged
* The read/write options are not what you expect
* blocking version async calls, making agents work
* startNotify and attribute caching
* dbus object lifecycle
* when multiple applications do BLE at the same time
