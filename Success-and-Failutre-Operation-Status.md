## Overview
``
 This documentation provides an overview of transfer progress tracking with success and failure counts, leveraging Qt's signals and slots mechanism for dynamic updates and event handling. 
``

### Signals and Slots: 
``
Qt uses signals and slots for inter-object communication. Signals ( successChanged, failChanged, etc.) are emitted to notify changes in properties or states, and slots (updateProgress, startTransfer, stopTransfer, etc.) are methods that respond to these signals or perform actions when called.
``
```cpp
 // Signals for notifying changes in success and fail counts
    void successChanged();
    void failChanged();

 // Slots for setting success and fail status
    void successStatus(int success);
    void failStatus(int fail);
```
### Member Variables: 
``
m_success, and m_fail are member variables that hold the current values of  success count, and fail count respectively.
``
``` cpp
    int m_success;  // Success count
    int m_fail;    // Fail count
```
###  Methods:

### Getters and Setters:
 Provide access to member variables and emit signals when the values change.
  ### Slots:
 Methods like startTransfer, stopTransfer, successStatus, and failStatus handle specific actions or state changes in the transfer process.

``` cpp
// Getter for success count
int TransferProgress::success() const
{
   return m_success;
}
// Setter for success count
void TransferProgress::setSuccess(int success)
{

    qDebug()<< "SetSuccess "<<success ;
}
// Getter for fail count
int TransferProgress::fail() const
{
   return m_fail;
}

// Setter for fail count
void TransferProgress::setFail(int fail)
{
    qDebug() << "setfail: "<< fail;
}
void TransferProgress::successStatus(int success)
{
    m_success = success; // Set the success status
    emit successChanged(); // Emit signal to notify success status change
}

void TransferProgress::failStatus(int fail)
{
    m_fail = fail; // Set the fail count
    emit failChanged(); // Emit signal to notify fail count change
}
```


