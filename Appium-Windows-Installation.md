## Node Installation
* Download `node.js` **installer** from [here](https://nodejs.org/en/download/)
* Accept terms and conditions and proceed forward for installation.
* On Custom Setup window, Select `Add to PATH` option and proceed `Next`.
* Click Install option to proceed with installation.
* Once Installation is finished, open command prompt and run `node -v` to check whether it node version installed is returned. e.g 
`$ node -v` <br/> 
`$ v8.9.3`

## Python Installation
* Download **Python Installer** (i.e) `Windows x86-64 executable installer` from [here](https://www.python.org/downloads/windows/)
* On Python Installation window, check `Add Python 3.6 to PATH` option in footer.
* On same window, select `Install Now` option. (Note: Make a note of the path where it is getting installed. e.g it will be something like this `C:\Users\YourUser\AppData\Local\Programs\Python\Python36`)
* Wait for the installation to complete.
* Once Installation is finished, open command prompt and run `python -V` to check whether it python version installed is returned. e.g <br/> 
`$ python -V`<br/> 
`$ Python 3.6.4`

## Java 8 JDK Installation
* Download Java 8 JDK from [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* Accept license agreement and download `jdk-8u151-windows-x64.exe` from above link.
* Install downloaded Java 8 JDK.
* ### **Configure environment variables:**
* System Properties -> Environment Variables -> System Variables -> New -> `JAVA_HOME` and Value as `C:Program Files\Java\jdk1.8.0_151` (path where JDK is installed)
* System Properties -> Environment Variables -> System Variables -> Select `Path` and Edit -> Add `%JAVA_HOME%\bin%`
* Once Environment variables are configured, open command prompt and run `java -v` and `echo $JAVA_HOME` to check whether java version installed is returned. e.g <br/> 
`$ java -version`<br/> 
`$ java version "1.8.0_101"<br/> 
Java(TM) SE Runtime Environment (build 1.8.0_101-b13)<br/> 
Java HotSpot(TM) 64-Bit Server VM (build 25.101-b13, mixed mode)`

## Appium Installation
* Open command prompt or terminal and type `npm install -g appium@beta` to install appium globally.
* Wait for installation to be completed successfully
* Check whether Appium is installed properly from command prompt through `appium --version` command.

## Android Studio & SDK Installation 
* Download Android Studio for windows from [here](https://developer.android.com/studio/index.html)
* Proceed Next and install android studio
* Open Android studio and create a new project with all default settings.
* 





