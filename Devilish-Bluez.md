Tricky issues when building any serious application with Bluez:

## Discovering devices
Discovery is one of the most complex things in Bluez. This is ironic because this complexity is caused by the mapping to DBus rather the discovery itself. When you call 'StartDiscovery' the following happens:

* when an advertising packet is found, Bluez checks if the device is already present on the DBus
* if it is not present yet, the object is created on the DBus and an InterfaceAdded signal is sent which contains all the properties known about that device at this point
* if the device is already present, e.g. because it is bonded or because it was already created, Bluez sends a PropertyChanged signal.
* when the advertising stops, Bluez will remove the device from the DBus after 30 seconds.

Ok, that may seem not so bad; just listen to InterfaceAdded and PropertiesChanged signals and we are done, right? WRONG!

The problem is that InterfaceAdded and PropertyChanged are broadcasted to anybody that is using Bluez on your system. So if there is another app doing BLE as well, you will receive signals 'caused' by that app as well. You can't say in Bluez 'only give me signals for things that my application did'. The signals are system wide and they are undirected broadcasts. So you need to deal with this in your code and know whether you are scanning and how to interpret the signals you receive.

The Next problem is that not every PropertyChanged signal is the result of a discovery. Once you connect to device you will also receive lots of PropertyChanged signals. So if you have an application that connects to various devices while scanning for more devices, you will need some logic to see which PropertyChanged signals are because of the discovery and which ones are because of connected devices.  Good luck with that...

Lastly, how do you know you are scanning? The adapter has a property `Discovering` so you might decide to look at that. But that property only indicates if the **adapter** is discoverying. It might not be your app that started the discovery! The adapter is a shared resource for all applications and is either discovering or not. Bluez has introduced the concept of 'discovery sessions' to make sure multiple applications can start and stop a discovery. The way that is works is as follows:
* Suppose the adapter is not scanning
* Application A calls StartDiscovery and the adapter starts a discovery. Application A now has a 'session'
* Application B calls StartDiscovery but since the adapter was already discovering, no changes to the adapter. Application B now also has a 'session' and there are 2 discovery sessions in total.
* Application A calls StopDiscovery but the adapter keeps on discovering because there is still a session for Application B.
* Application A will keep on receiving InterfaceAdded/PropertyChanged signals if it remained subscribed to those.
* Application B calls StopDiscovery and since it had the last session, the adapter will not stop discovery

On top of that we have to understand discovery filters! Each application can set its own discovery filters. Bluez 'merges' those filters so that all devices are discovered. Since the adapter is a shared resource, merging discovery filters will lead to a widening of the filter critera:
* Application A sets a filter for UUID 1
* Application B sets a filter for UUID 2
* Bluez will not allow results that match either UUID 1 or UUID 2
* All applications will receive signals matching either filter.

Still think discovery is easy?

In BINC I implemented the following logic:
- The adapter class listens to 'interface-added' signals for the adapter and 'properties-change' for devices
- The adapter class sets a discovery filter with some service UUIDs. It stores a copy of the filter for later checks.
- When the method call 'StartDiscovery' succeeds, assume we have a 'session'. Ignore the adapter property 'discovering'.
- If we don't have a session, then ignore all 'interface-added' signals.
- If we don't have a session, then ignore all 'properties-change' signals from unconnected devices.
- Deal with 'properties-changed' signals only for devices that we connected ourselves.
- If we have a session and we get a 'interface-added' signal, we double-check if it matches the discovery filter because other apps may have 'widened' the filter by setting less restrictive filters. If it matches the discovery filter we have found a valid discovery result.
- If we have a session and get a 'properties-changed' signal, we check a bunch of conditions to see if it is a discovery result: 1) must be for a disconnected device, 2) must match the scan filter, 3) the property must be RSSI, ServiceData or ManufacturerData (as those are the only properties that can change during a discovery). If all conditions are satisfied, it is a valid discovery result.
- When we call 'StopDiscovery' and succeeds, we assume the session is stopped.











## An interface has been added, is it a peripheral or a central?

## Notifications and attribute caching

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

