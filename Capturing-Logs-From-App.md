The user application can set log level of the logging and save log to files using Webex SDK interface.

# Log level

There are following 7 levels for logging
```
public enum LogLevel {
    NO, ERROR, WARNING, INFO, DEBUG, VERBOSE, ALL
}
```

and the log level can be set with 
```
webex.setLogLevel(Webex.LogLevel.DEBUG)
```
# Log capture

Webex SDK offers a log capture utils to read from logcat

|Webex SDK|Log Capture|
|--------|:-----|
|LogLevel.NO|adb logcat *:S \| grep \<processId\>|
|LogLevel.ERROR|adb logcat *:E \| grep \<processId\>|
|LogLevel.WARN|adb logcat *:W \| grep \<processId\>|
|LogLevel.INFO|adb logcat SQ:W wels:W *:I \| grep \<processId\>|
|LogLevel.DEBUG|adb logcat SQ:W wels:W UTIL:W *:&#68; \| grep \<processId\>|
|LogLevel.VERBOSE|adb logcat *:V \| grep \<processId\>|
|LogLevel.ALL|adb logcat *:V|

and write the output to a rolling set of files in the app’s external `cache/logs` storage, which is `/sdcard/Android/data/\<application package\>/cache/logs/` specifically.
The number and size of files is currently hard-coded below and start at zero (e.g. `cache/logs/ssdk0.log`).
```
private static final int  MAX_DEBUG_LOG_FILES = 5;
private static final int  MAX_RELEASE_LOG_FILES = 5;
protected static final long MAX_LOG_FILE_SIZE = 20 * 1024 * 1024; // 20MB file size