## OverView

This document provides an overview of the progress bars used in the UUU_Tool project. The progress bars indicate the status of transfer operations in the application. There are two progress bars: one for single transfer progress and one for overall progress.

### Progress Bar and Types in UUU_Tool

### 1. Single file Transfer Progress Bar. (Tracks progress for individual file transfers initiated through the application)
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
*  **Purpose**: This progress bar (progressBar) visualizes the progress of a single file transfer.
* **Usage**: Its value property is bound to transferProgress.progress, which reflects the current progress of the ongoing file transfer. The connectedDevices.length > 0 condition ensures that the progress bar is only active when at least one device is connected.
* **Visual Representation**: The width of the inner Rectangle (p1id) within the progress bar changes dynamically based on the value, giving a visual indication of the current progress. Colors change to reflect different states (red for stopped, green for completed, colors.inprogresscolor for ongoing).

### 2. Over all file Transfer Progress Bar. (Displays aggregated progress across all ongoing file transfers)

```qml
ProgressBar {
    id: progressBar2
    implicitWidth: parent.width - 10
    implicitHeight: 43
    Layout.alignment: Qt.AlignBottom | Qt.AlignHCenter
    value: transferProgress.overallProgress && connectedDevices.length > 0 ? transferProgress.overallProgress : 0

    contentItem: Rectangle {
        border.color: colors.bordercolor
        clip: true
        color: colors.backgroundcolor
        border.width: 2

        Rectangle {
            anchors.top: parent.top
            anchors.left: parent.left
            implicitWidth: parent.width * parent.parent.value
            implicitHeight: parent.height
            color: (mfgPopup.stoped===true)?"red":(parent.width === implicitWidth) ? "green":colors.inprogresscolor
        }
    }
}
```
* **Purpose**: This progress bar (progressBar2) represents the overall progress of all ongoing file transfers.
* **Usage**: Similar to progressBar, its value property (transferProgress.overallProgress) tracks the aggregated progress across all file transfers. It also respects the condition connectedDevices.length > 0 to ensure it only displays when devices are connected.
* **Visual Representation**: The width of the inner Rectangle (singleFileprogressId) within the progress bar changes dynamically based on value, indicating the overall progress. It uses colors (red, green, colors.inprogresscolor) to signify different states (stopped, completed, ongoing).