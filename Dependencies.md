## Java JDK 1.6
IntelliJ IDEA [runs on JDK 1.6](http://devnet.jetbrains.com/thread/443556) on Mac OS X.  Compiling the plugin with 1.7 (or newer) will cause `Unsupported major.minor version` errors for most users.  It is recommended to compile with JDK 1.6.  If you are using Mac, you can go to https://developer.apple.com/downloads/, search for "java", then download the most recent package.

**Note:** You can get around this restriction by forcing the JVM version from the Info.plist file.

To force running under JDK 1.7, edit the **/Applications/\<Product\>.app/Contents/Info.plist** file and change **JVMVersion** from **1.6\*** to **1.7\***

```xml
<key>JVMVersion</key>
<string>1.7*</string>
```

https://intellij-support.jetbrains.com/entries/23455956-Selecting-the-JDK-version-the-IDE-will-run-under

**Note** - Using JDK 1.8 seems to create some issues when targeting 1.6 -

http://www.draconianoverlord.com/2014/04/01/jdk-compatibility.html

## IntelliJ 13.1.5 / IDEA IC-135.1289

You should be running at least IntelliJ 13.1.5 (see [#70](https://github.com/carymrobbins/intellij-haskforce/issues/70)).  If you are building the plugin, your IntelliJ Platform Plugin SDK should be at least 135.1289.

**Note** - IntelliJ 14 will bundle JRE 1.8.  We will (probably) eventually require IntelliJ 14 so we can take advantage of all of the JDK 1.8 goodies.