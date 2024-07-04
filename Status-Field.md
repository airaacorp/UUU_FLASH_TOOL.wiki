## Overview
 
This documentation outlines the Status Field employed in the project like InProgress, Done, Device connected, No device is connected and Device disconnected.
 
## USBMonitor Class
 
The USBMonitor class provides device connection status for the file transfer process.
 
### Class Definition
 
```cpp
class USBMonitor : public QObject
{
    Q_OBJECT
public:
    explicit USBMonitor(QObject *parent = nullptr);
 
signals:
    // Signals emitted when USB events occur
    void usbDeviceConnected(const QString &devicePath);
    void usbDeviceDisconnected(const QString &devicePath);
};
```
**Connections**
 
The Connections component monitors signals from the usbMonitor object and updates the statusLabel text to reflect the USB device status.
 
```qml
Connections {
     target: usbMonitor
     // UPdates the statusLabel as "Device connected"
     function onUsbDeviceConnected(devicePath) {          
         statusLabel.text = "  Device connected";    
     }
     // UPdates the statusLabel as "Device disconnected"
     function onUsbDeviceDisconnected(devicePath) {
         statusLabel.text = "  Device disconnected";
     }
}
```
 
## TransferProgress Class
 
The TransferProgress class provides status for the file transfer process.
 
### Class Definition
 
```cpp
class TransferProgress : public QObject
{
    Q_OBJECT
public:
    explicit TransferProgress(QObject *parent = nullptr);
signals:
    // Signal emitted when a file transfer starts
    void transferStarted();
    // Signal emitted when a file transfer completes
    void transferCompleted();
};
};
```
**Connections**
 
The Connections component monitors signals from the transferProgress object and 
updates the statusLabel text to reflect the file transfer status.
 
```qml
Connections{
     target: transferProgress
     //onTransferStarted is the handler for the transferStarted signal emitted by the transferProgress object
     onTransferStarted: {
         statusLabel.text = "  In Progress  "
     }
     //onTransferCompleted is the handler for the transferCompleted signal emitted by the transferProgress object.
     onTransferCompleted: {
         statusLabel.text = "   Done  "
     }
}
```