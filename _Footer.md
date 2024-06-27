# Progress_Bar

### ProgressBar OverView

The QML Progress Bar component (mfgPopup) is designed to manage and display the progress of file transfers and USB device connections in the UUU_Tool project.
Components

####     TransferProgress
        Handles backend communication and updates frontend UI with transfer progress.
        Emits signals for transfer events (onTransferStarted, onTransferCompleted).

###     UI Elements

        Progress Bars
            progressBar: Displays progress of current transfer.
            progressBar2: Displays overall progress of all transfers.

        Labels
            statusLabel: Displays current status messages (e.g., "No device is connected", "In Progress", "Done").

        Buttons
            startButton: Initiates or stops transfers.
            exitButton: Closes the popup.

        Text Fields
            driveTextField: Lists connected USB drives.

### Signals

    Signals
        startClicked: Emitted when the user clicks the start button.
        stopClicked: Emitted when the user clicks the stop button.
        existClicked: Emitted when the user clicks the exit button.

### Properties

    Properties
        connectedDevices: Array of connected USB device names.
        stoped: Boolean indicating whether the transfer is stopped.