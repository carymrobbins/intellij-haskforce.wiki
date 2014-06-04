## Java JDK 1.6
IntelliJ IDEA [runs on JDK 1.6](http://devnet.jetbrains.com/thread/443556) on Mac OS X.  Compiling the plugin with 1.7 (or newer) will cause `Unsupported major.minor version` errors for most users.  It is recommended to compile with JDK 1.6.  If you are using Mac, you can go to https://developer.apple.com/downloads/, search for "java", then download the most recent package.

## IDEA IC-135.690

Your IntelliJ Platform Plugin SDK should be at least 135.690.  Earlier versions, at the very least, will fail unit tests (e.g. the commenter tests give a "has no selection in text" error).