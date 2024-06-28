## OverView

This document provides an overview of the progress bars used in the `UUU_Tool project`. There are two `ProgressBar` components that show various parts of the transfer process.

### Single Transfer Progress Bar.
The single transfer progress bar displays the progress of the current transfer operation. It is updated dynamically based on the `transfer progress`.


```qml
ProgressBar {
    id: progressBar
    implicitWidth: parent.width - 10
    implicitHeight: 32
    Layout.alignment: Qt.AlignHCenter
    value: transferProgress.progress && connectedDevices.length > 0 ? transferProgress.progress : 0

    contentItem: Rectangle {
        border.color: colors.bordercolor
        border.width: 2
        clip: true
        color: colors.backgroundcolor

        Rectangle {
            anchors.top: parent.top
            anchors.left: parent.left
            implicitWidth: parent.width * parent.parent.value
            implicitHeight: parent.height
            color: (mfgPopup.stoped===true)?"red":(progressBar.value===1)?"green":colors.inprogresscolor
        }
    }
}
```
### Attributes

* **value**: Represents the progress of the `current transfer`. It is updated dynamically based on `transferProgress.progress`.
* **contentItem**: A Rectangle element that visually represents the progress. The color changes based on the state of the transfer (in-progress,         stopped, or completed).

### Behavior

* The progress bar only updates if there is at least `one connected` device.
* The bar's color changes to green when the transfer is complete, red when the transfer is stopped, and another color during the transfer.

### Overall Progress Bar

The overall progress bar is represented by the ProgressBar element with the id: progressBar2.

```qml
ProgressBar {
    id: progressBar2
    implicitWidth: parent.width - 10
    implicitHeight: 43
    Layout.alignment: Qt.AlignBottom | Qt.AlignHCenter
    // Do not allow the user to start and show progressbar2 also without connecting the device min 1 device
    value: transferProgress.overallProgress && connectedDevices.length > 0 ? transferProgress.overallProgress : 0
    contentItem: Rectangle {
        border.color: colors.bordercolor
        clip: true
        color: colors.backgroundcolor
        border.width: 2

        Rectangle {
            id: singleFileprogressId
            anchors.top: parent.top
            anchors.left: parent.left
            implicitWidth: parent.width * parent.parent.value
            implicitHeight: parent.height
            color: (mfgPopup.stoped === true) ? "red" : (parent.width === implicitWidth) ? "green" : colors.inprogresscolor
        }
    }
}
```
### Attributes

* value: Represents the overall progress of `all transfer operations`. It is updated dynamically based on `transferProgress.overallProgress`.
* contentItem: A Rectangle element that visually represents the aggregated progress. The color changes based on the state of the transfer (in-progress, stopped, or completed).

### Behavior

* The progress bar only updates if there is at least `one connected` device.
* The bar's color changes to green when all transfers are complete, red when the transfer is stopped, and another color during the transfer.

### TransferProgress Integration

Both progress bars interact with the `TransferProgress` component, which connects the `backend` to the `frontend` and provides the `progress` and `overallProgress` properties.

### Signal Handling

1. **Transfer Started**

```qml
onTransferStarted: {
    statusLabel.text = "  In Progress  "
}
```
* Updates the `statusLabel` text to indicate that the transfer is in progress.

2. **Transfer Completed**

```qml
onTransferCompleted: {
    statusLabel.text = "   Done  "
}
```
* Updates the `statusLabel` text to indicate that the transfer is complete.

### Enabling/Disabling Progress Bars

* The progress bars are only enabled and visible when there is at least one connected device (`connectedDevices.length > 0`).
* The progress values are set to `0` if no device is connected.

### Summary

The progress bars in the UUU_Tool project provide a visual representation of transfer progress, both for `individual transfers` and `overall operations`. The colors and values of the `progress bars` are dynamically updated based on the state of the transfer operations, offering a clear and immediate view of the transfer status.