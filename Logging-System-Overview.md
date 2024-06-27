This documentation provides an overview of the logging mechanisms implemented in the project. 
It includes details on generating log file names, logging activity messages, and custom message handling for Qt's logging system.

# **Components of the Logging System**

* `generateLogFileName`: Generates a log file name based on the current date and time.
* `logActivity`: Logs an activity message to the log file.
* `initializeLogging`: Initializes the logging system by setting up the log file path and message handler.
* `customMessageHandler`: Custom message handler for Qt's logging system.

# **Detailed Function Descriptions**

`generateLogFileName()`:

* **Purpose** : Generates a log file name based on the current date and time.
* **Returns** : A string containing the generated log file name (e.g., `"UUU_Logs_%Y%m%d_%H%M%S.txt"`).

`initializeLogging()`:

* **Purpose** : Initializes the logging system by setting up the log file path and message handler.
* **Steps** : 

    * Defines the directory where log files will be stored.
    * Creates the directory if it does not exist.
    * Generates a new log file name if logFilePath is empty.
    * Installs a custom message handler for Qt logging.

`logActivity(const std::string& activity)` : 

* **Purpose** : Logs an activity message to the log file.
* **Steps**
  * Ensures thread safety with a mutex to prevent simultaneous access.
  * Opens the log file in append mode to add new entries.
  * Retrieves the current time and formats it as YYYY-MM-DD HH:MM:SS.
  * Writes the formatted timestamp along with the activity to the log file.
  * Closes the log file after writing the entry.
  * Outputs an error message to std::cerr if the log file fails to open.

`customMessageHandler(QtMsgType type, const QMessageLogContext &context, const QString &msg) `

* **Purpose**: Custom message handler for Qt logging, writes log messages to the log file (`logFilePath`).

* **Parameters:**: 
   
     * type: The type of the log message (e.g., debug, info, warning, etc.).
     * context: The context information about the log message.
     * msg: The log message content.

**Steps**:

* Ensures thread safety with a mutex.
* Opens the log file in append mode.
* Writes the log message with a timestamp and log level to the file.
* Closes the log file.
* Outputs an error message to std::cerr if the log file fails to open.

**# Activity For Logging**

```cpp
/**
 * @brief Logs an activity message to the log file.
 * @param activity The activity message to log.
 */
void logActivity(const std::string& activity) {
    std::lock_guard<std::mutex> guard(logMutex);
    std::ofstream logFile(logFilePath, std::ios_base::app);
    if (logFile.is_open()) {
        std::time_t now = std::time(nullptr);
        struct tm timeinfo;
        localtime_r(&now, &timeinfo);

        char timeBuf[100];
        std::strftime(timeBuf, sizeof(timeBuf), "%Y-%m-%d %H:%M:%S", &timeinfo);

        logFile << timeBuf << " - " << activity << std::endl;
        logFile.close();
    } else {
        std::cerr << "Error opening log file: " << logFilePath << std::endl;
    }
}
```
 
**# Log Storage Location And Directory Creation**

```cpp
/**
 * @brief Initializes the logging system, setting up the log file path and message handler.
 * Directory where log files will be stored
 * Create the directory if it does not exist
 * Generate new logfile name if logFilePath is empty
 * Install custom message handler for Qt logging
 */
void initializeLogging() {

    QString logDirPath = QDir::homePath() + "/Downloads/UUU-Tool-Logs";

    QDir logDir(logDirPath);
    if (!logDir.exists() && !logDir.mkpath(".")) {
        std::cerr << "Error creating log directory: " << logDirPath.toStdString() << std::endl;
        return;
    }

    if (logFilePath.empty()) {
        logFilePath = logDirPath.toStdString() + "/" + generateLogFileName();
        qDebug() << "logFilePath: " + QString::fromStdString(logFilePath);
        logActivity("Log file path set to: " + logFilePath);
    }

    //Function call
    qInstallMessageHandler(customMessageHandler);
}
```

This logger class will using in every class of this project which is used to capture the each and every moment of the application and storing it in log generated log file. 




