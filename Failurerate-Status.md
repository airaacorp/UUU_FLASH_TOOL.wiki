## Overview

This documentation provides an overview of the failurerate status implemented in the project.
The failurerate emits a signal and is updated based on successful and failed operations
during the transfer process.

### TransferProgress Class

The TransferProgress class provides failurerate status for the file transfer process.

#### Class Definition

```cpp
class TransferProgress : public QObject
{
    Q_OBJECT
    Q_PROPERTY(double failureRate READ failureRate NOTIFY failureRateChanged)
public:
    explicit TransferProgress(QObject *parent = nullptr);
    double failureRate() const;
signals:
    void failureRateChanged();
private slots:
    void updateFailureRate(int failureOperations, int successOperations);
private:
    double m_failureRate; 
};
};
```
**Signal**

Signal emitted when the failurerate property changes

`void failureRateChanged();`

**Private Slot**

Slot to Update the failurerate based on failed and successful operations

`void updateFailureRate(int failureOperations, int successOperations);`

**Private Member**

Private member to hold the current failurerate

 `double m_failureRate;` 

**Getter Method**

```cpp
/**
* @brief TransferProgress::failureRate
* indicating current failurerate of file transfer operations
* @return  failurerate percentage
*/
double TransferProgress::failureRate() const
{
    return m_failureRate;
}
```

**# Calculating and updating the failurerate**

```cpp
/**
* @brief TransferProgress::updateFailureRate
* Updating the failurerate based on failed and successful operations of filetransfer
* Calculating failure rate as percentage
* @return emits relevant signal and updates the failurerate.
*/
void TransferProgress::updateFailureRate(int failureOperations, int successOperations)
    double totalTransfers = failureOperations + successOperations;
    if(totalTransfers == 0){
        m_failureRate = 0.0;
    } else {
        m_failureRate = (failureOperations / totalTransfers) * 100;  
    }
    emit failureRateChanged();
}
```
The updateFailureRate function will be called whenever the success and failed operations 
are updated and failurerate property will updated dynamically in userinterface
using `transferProgress.failureRate` 
