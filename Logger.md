A configurable logger that logs things to the console or to a file.

There are three constructors you can use, the default constructor will by default, set the error and event log to the 
console, which one would mostly use for development.  The next constructor will take a String `appSupportPath`, which 
is the support directory where your logs, and probably some settings files will live.  The last overloaded constructor 
can take both a String `appSupportPath` and a boolean `developerMode`, which is a boolean used to determine if the 
logger should override the error log and event log and instead log to the console.

**Example Usage:**

```java
public class Main {
    public static void main(String[] args) {
        // initialize the logger
        Logger logger = new Logger("path/to/support/directory", true);
        
        // use the logger
        try {
            doSomething();
            logger.logEvent("Something successfully done!");
        } catch (Exception e) {
            logger.logError("Something went wrong!");
            // or
            logger.logError("Something went wrong, but with an exception!", e);
        }
    }
}
```

The code above will result in log messages that look something like this:
```log
[01/02/03 04:05] SomeClassName.SomeMethod - Something successfully done!
[01/02/03 04:05] SomeClassName.SomeMethod:99 - Something went wrong!
[01/02/03 04:05] SomeClassName.SomeMethod:99 - Something went wrong, but with an exception!
                 Exception Details:  Exception message
```