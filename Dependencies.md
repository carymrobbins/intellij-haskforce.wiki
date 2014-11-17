## Java JDK 1.6
You can run this plugin with higher versions of the Java, but we should always target 1.6.  This is because IntelliJ IDEA [runs on JDK 1.6](http://devnet.jetbrains.com/thread/443556) on Mac OS X.  Compiling the plugin with 1.7 (or newer) will cause `Unsupported major.minor version` errors for most users.  If you are using Mac, you can go to https://developer.apple.com/downloads/, search for "java", then download the most recent package.

**Note:** You can get around this restriction by forcing the JVM version from the Info.plist file.

To force running under JDK 1.7, edit the **/Applications/\<Product\>.app/Contents/Info.plist** file and change **JVMVersion** from **1.6\*** to **1.7\*** (or **1.8\*** if you have it).  Note that you might run into some [issues](https://github.com/carymrobbins/intellij-haskforce/wiki/HaskForce-Documentation#intellij-issues) if you do this.

https://intellij-support.jetbrains.com/entries/23455956-Selecting-the-JDK-version-the-IDE-will-run-under

**Note** - Using JDK 1.8 seems to create some issues when targeting 1.6 -

http://www.draconianoverlord.com/2014/04/01/jdk-compatibility.html

## IntelliJ 13.1.5 / IDEA IC-135.1289

You should be running at least IntelliJ 13.1.5 (see [#70](https://github.com/carymrobbins/intellij-haskforce/issues/70)).  If you are building the plugin, your IntelliJ Platform Plugin SDK should be at least 135.1289.

## Grammar Kit == 1.1.9 (Not 1.1.10)

Grammar Kit 1.1.10 has a [bug](https://github.com/JetBrains/Grammar-Kit/issues/51) which fails to generate certain methods, so we need to use 1.1.9 until this is resolved.  You can grab this version of the plugin from the [Grammar Kit releases page](https://github.com/JetBrains/Grammar-Kit/releases).