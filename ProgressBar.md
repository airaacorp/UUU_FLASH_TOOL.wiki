## OverView

The ProgressBar component in the mfgPopup serves to visually represent the progress of file transfers initiated through the application. It provides real-time feedback to users on the completion status of individual file transfers and overall operations.

### Progress Bar and Types in UUU_Tool

1. Single file Transfer Progress Bar. (Tracks progress for individual file transfers initiated through the application)
```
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
1. Over all file Transfer Progress Bar. (Displays aggregated progress across all ongoing file transfers)

