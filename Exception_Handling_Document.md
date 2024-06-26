## Overview

This documentation provides an overview of the exception handling mechanisms implemented in the project, detailing error codes, messages, and how exceptions are handled.

### CustomException Class

The `CustomException` class extends `std::exception` to provide custom error messages and error codes for specific scenarios.

#### Class Definition

```cpp
class CustomException : public std::exception {
public:
    explicit CustomException(const std::string& message, int errorCode) : message_(message), errorCode_(errorCode) {}
    virtual const char* what() const noexcept override {
        return message_.c_str();
    }
    int errorCode() const {
        return errorCode_;
    }
private:
    std::string message_;
    int errorCode_;
};
```
## Error Codes and Messages

* The CustomException class and its definition are presented first.
* Following the class definition, the "Error Codes and Messages" section lists both success and failure codes with their descriptions.
* Lastly, the usage example demonstrates how to use CustomException in a C++ `try-catch block`, showcasing how ExceptionHandler::handleException(e) could be used to handle exceptions.

### Success Codes:

* ERROR_FLASH_SUCCESS: Successful flashing operation.
* ERROR_PROGRESSBAR_INITIATED: Progressbar initiated successfully.
* ERROR_PROGRESSBAR_INPROGRESS : Progressbar is inprogress.
* ERROR_PROGRESSBAR_COMPLETED : Progressbar completed.

### Failure Codes:

* ERROR_FLASH_FAILURE: Flashing operation failed.
* ERROR_BAD_CONNECTION: Bad connection detected.
* ERROR_FAILURE: General failure code.

# Usage Example

```cpp 
try {
    //it may throw CustomException
    throw CustomException("Flashing failed", ERROR_FLASH_FAILURE);
} catch (const CustomException& e) {
    ExceptionHandler::handleException(e);
}
```

# **ExceptionHandler Class**

The ExceptionHandler class provides methods to handle exceptions and log error messages to a file.

## **Class Definition**

```cpp
class ExceptionHandler {
public:
    static void handleException(const CustomException& e);
    static void logError(const std::string& errorMessage, int errorCode);
};
```
# **Methods Used In This Class**

* `handleException`: Handles instances of `CustomException` by logging the error message and code.
* `logError`: Logs general error messages and codes.

