This project is designed to monitor USB events on a system using Qt and Netlink sockets. 
It emits signals for USB device connections and disconnections.

**Key Features** :

* Monitors USB events
* Emits signals for USB device connections/disconnections
* Uses Qt and Netlink sockets

**Prerequisites** : 

* Qt 5.x or later
* C++ compiler (e.g., g++)

**Class Documentation**

* `void usbDeviceConnected(const QString &devicePath);`
* `void usbDeviceDisconnected(const QString &devicePath);`
* `void usbPortConnected(const QString &portDetails, const QString &portNumber, const QString &hubNumber);`
* `void usbPortDisconnected(const QString &portDetails, const QString &portNumber, const QString &hubNumber);`

**Private Slots**

`processNetlinkData();`

**Private Members**

* `int m_socket;` // Netlink socket descriptor
* `QSocketNotifier` *m_notifier; // Notifier for Netlink socket events

**Example Usage**

Connect signals to slots:

```cpp
USBMonitor monitor;
connect(&monitor, &USBMonitor::usbDeviceConnected, [](const QString &devicePath) {
    qDebug() << "USB Device Connected:" << devicePath;
});
connect(&monitor, &USBMonitor::usbDeviceDisconnected, [](const QString &devicePath) {
    qDebug() << "USB Device Disconnected:" << devicePath;
});
```

**Exception Handling**

```cpp
try {
    // it may throw an exception
} catch (const CustomException &e) {
    ExceptionHandler::handleException(e);
}
```

**Logging**

```cpp
logActivity("This is a log message.");
```


