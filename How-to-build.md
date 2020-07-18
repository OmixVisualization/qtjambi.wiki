# How to build QtJambi
## Requirements
* [Apache Ant](https://ant.apache.org/) (min. 1.10.x)
* Java Development Kit (e.g. [OpenJDK](https://adoptopenjdk.net/), tested with Java 1.8 and 14)
* Qt 5.15 (using the Qt Online Installer)
* C++ compiler (XCode, Clang, MinGW, MSVC2019)
* chrpath (Linux only)

## Building QtJambi
Edit property `qtjambi.skipped.modules` in `build.properties` to exclude Qt modules you don't need to generate.

### Windows
* Open the Visual Studio command prompt for x64 architecture.
> to be found in: --> Start Menu --> Programs --> Visual Studio 2019 --> Visual Studio Tools --> VC

(Alternatively, open a command prompt and set path to MinGW.)

* Change to directory of your QtJambi clone

* Set paths:

`> set JAVA_HOME=_path to your java jdk_`

`> set PATH=...\apache-ant-1.10.3\bin;%PATH%`

`> set QTDIR=C:\Qt\5.15.0\msvc2019_64`

### Linux and macOS

* Open a shell and change to directory of your QtJambi clone

* Set paths:

`> export JAVA_HOME=_path to your java jdk_`

`> export QTDIR=/opt/Qt/5.15.0/gcc_64`

### All platforms

* build QtJambi:

`> ant all`

(This step may take several hours.)

* optionally, create and run unit tests:

`> ant tests.compile tests.run`

* Find unit test results here: `build/tests/TestResults-release`

* Finally, find all Java libraries in directory `jars` and all native libraries in `platform-output`.

## QtJambi Modules

Following Qt modules are available in QtJambi:

* [QtCore](https://doc.qt.io/qt-5/qtcore-index.html), [QtGui](https://doc.qt.io/qt-5/qtgui-index.html) and [QtWidgets](https://doc.qt.io/qt-5/qtwidgets-index.html) in **qtjambi-5.15.jar**
* [QtBluetooth](https://doc.qt.io/qt-5/qtbluetooth-index.html) in **qtjambi-bluetooth-5.15.jar**
* **qtjambi-concurrent-5.15.jar**
* **qtjambi-dbus-5.15.jar**
* **qtjambi-gamepad-5.15.jar**
* **qtjambi-help-5.15.jar**
* **qtjambi-location-5.15.jar**
* **qtjambi-macextras-5.15.jar**
* **qtjambi-multimedia-5.15.jar**
* **qtjambi-network-5.15.jar**
* **qtjambi-networkauth-5.15.jar**
* **qtjambi-positioning-5.15.jar**
* **qtjambi-printsupport-5.15.jar**
* **qtjambi-qml-5.15.jar**
* **qtjambi-qt3danimation-5.15.jar**
* **qtjambi-qt3dcore-5.15.jar**
* **qtjambi-qt3dextras-5.15.jar**
* **qtjambi-qt3dinput-5.15.jar**
* **qtjambi-qt3dlogic-5.15.jar**
* **qtjambi-qt3dquick-5.15.jar**
* **qtjambi-qt3dquickextras-5.15.jar**
* **qtjambi-qt3dquickscene2d-5.15.jar**
* **qtjambi-qt3drender-5.15.jar**
* **qtjambi-quick-5.15.jar**
* **qtjambi-quickcontrols2-5.15.jar**
* **qtjambi-quickwidgets-5.15.jar**
* **qtjambi-remoteobjects-5.15.jar**
* **qtjambi-script-5.15.jar**
* **qtjambi-scripttools-5.15.jar**
* **qtjambi-scxml-5.15.jar**
* **qtjambi-sensors-5.15.jar**
* **qtjambi-serialbus-5.15.jar**
* **qtjambi-serialport-5.15.jar**
* **qtjambi-sql-5.15.jar**
* **qtjambi-svg-5.15.jar**
* **qtjambi-test-5.15.jar**
* **qtjambi-texttospeech-5.15.jar**
* **qtjambi-webchannel-5.15.jar**
* **qtjambi-webengine-5.15.jar**
* **qtjambi-webenginecore-5.15.jar**
* **qtjambi-webenginewidgets-5.15.jar**
* **qtjambi-websockets-5.15.jar**
* **qtjambi-webview-5.15.jar**
* **qtjambi-winextras-5.15.jar**
* **qtjambi-x11extras-5.15.jar**
* **qtjambi-xml-5.15.jar**
* **qtjambi-xmlpatterns-5.15.jar**