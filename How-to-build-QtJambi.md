# Requirements
* [Apache Ant](https://ant.apache.org/) (min. 1.10.x)
* Java Development Kit (e.g. [OpenJDK](https://adoptopenjdk.net/), tested with Java 1.8 and 14)
* Qt 5.15 or 6.x (using the Qt Online Installer)
* C++ compiler (XCode, Clang, MinGW, MSVC2019)
* chrpath (Linux only)

# Building QtJambi
Edit property `qtjambi.skipped.modules` in `build.properties` to exclude Qt modules you don't need to generate.

## Windows
* Open the Visual Studio command prompt for x64 architecture.
> to be found in: --> Start Menu --> Programs --> Visual Studio 2019 --> Visual Studio Tools --> VC

(Alternatively, open a command prompt and set path to MinGW.)

* Change to directory of your QtJambi clone

* Set paths:

`> set JAVA_HOME_TARGET=path to your java jdk`

`> set PATH=...\apache-ant-1.10.3\bin;%PATH%`

`> set QTDIR=C:\Qt\6.0.0\msvc2019_64`

## Linux and macOS

* Open a shell and change to directory of your QtJambi clone

* Set paths:

`> export JAVA_HOME_TARGET=path to your java jdk`

`> export QTDIR=/opt/Qt/5.15.0/gcc_64`

## All platforms

* build QtJambi:

`> ant all`

(This step may take several hours.)

* optionally, create and run unit tests:

`> ant tests.generate tests.run`

* Find unit test results here: `build/tests/TestResults-release` and `build/tests/TestResults-debug`.

* Finally, find all Java libraries in directory `deployment` and all native libraries in the platform, compiler and configuration specific subdirectory, e.g. `win64/msvc2019x64/release`.

## JDK 1.8 Build

If you want to build Java binaries for JDK 1.8 initially set path to a coresponding JDK in addition to a JDK 11 or higher:

`> set JAVA8_HOME_TARGET=path to your java jdk 1.8`

or

`> export JAVA8_HOME_TARGET=path to your java jdk 1.8`


# Qt5 Modules

Following **Qt5** modules are available in QtJambi:

## Qt Essentials

* [QtCore](https://doc.qt.io/qt-5/qtcore-index.html), [QtGui](https://doc.qt.io/qt-5/qtgui-index.html), [QtWidgets](https://doc.qt.io/qt-5/qtwidgets-index.html) and [Platform Headers](https://doc.qt.io/qt-5/qtplatformheaders-index.html) in **qtjambi-5.15.jar**
* [QtMultimedia](https://doc.qt.io/qt-5/qtmultimedia-index.html) and [QtMultimediaWidgets](https://doc.qt.io/qt-5/qtmultimediawidgets-index.html) in **qtjambi-multimedia-5.15.jar**
* [QtNetwork](https://doc.qt.io/qt-5/qtnetwork-index.html) in **qtjambi-network-5.15.jar**
* [QtQml](https://doc.qt.io/qt-5/qtqml-index.html) in **qtjambi-qml-5.15.jar**
* [QtQuick](https://doc.qt.io/qt-5/qtquick-index.html) in **qtjambi-quick-5.15.jar**
* [QtQuickControls2](https://doc.qt.io/qt-5/qtquickcontrols-index.html) in **qtjambi-quickcontrols-5.15.jar**
* [QtSql](https://doc.qt.io/qt-5/qtsql-index.html) in **qtjambi-sql-5.15.jar**
* [QtTest](https://doc.qt.io/qt-5/qttest-index.html) in **qtjambi-test-5.15.jar**

## Qt Add-Ons

* [QtBluetooth](https://doc.qt.io/qt-5/qtbluetooth-index.html) in **qtjambi-bluetooth-5.15.jar**
* [QtConcurrent](https://doc.qt.io/qt-5/qtconcurrent-index.html) in **qtjambi-concurrent-5.15.jar**
* [QtDBus](https://doc.qt.io/qt-5/qtdbus-index.html) in **qtjambi-dbus-5.15.jar**
* [QtGamepad](https://doc.qt.io/qt-5/qtgamepad-index.html) in **qtjambi-gamepad-5.15.jar**
* [QtHelp](https://doc.qt.io/qt-5/qthelp-index.html) in **qtjambi-help-5.15.jar**
* [QtLocation](https://doc.qt.io/qt-5/qtlocation-index.html) in **qtjambi-location-5.15.jar**
* [QtNfc](https://doc.qt.io/qt-5/qtnfc-index.html) in **qtjambi-nfc-5.15.jar**
* [QtNetworkAuth](https://doc.qt.io/qt-5/qtnetworkauth-index.html) in **qtjambi-networkauth-5.15.jar**
* [QtPositioning](https://doc.qt.io/qt-5/qtpositioning-index.html) in **qtjambi-positioning-5.15.jar**
* [QtPrintSupport](https://doc.qt.io/qt-5/qtprintsupport-index.html) in **qtjambi-printsupport-5.15.jar**
* [QtQuickWidgets](https://doc.qt.io/qt-5/qtquickwidgets-module.html) in **qtjambi-quickwidgets-5.15.jar**
* [QtRemoteObjects](https://doc.qt.io/qt-5/qtremoteobjects-index.html#qt-remote-objects) in **qtjambi-remoteobjects-5.15.jar**
* [QtScript](https://doc.qt.io/qt-5/qtscript-index.html) in **qtjambi-script-5.15.jar**
* [QtScriptTools](https://doc.qt.io/qt-5/qtscripttools-index.html) in **qtjambi-scripttools-5.15.jar**
* [QtScxml](https://doc.qt.io/qt-5/qtscxml-index.html) in **qtjambi-scxml-5.15.jar**
* [QtSensors](https://doc.qt.io/qt-5/qtsensors-index.html) in **qtjambi-sensors-5.15.jar**
* [QtSerialBus](https://doc.qt.io/qt-5/qtserialbus-index.html) in **qtjambi-serialbus-5.15.jar**
* [QtSerialPort](https://doc.qt.io/qt-5/qtserialport-index.html) in **qtjambi-serialport-5.15.jar**
* [QtSvg](https://doc.qt.io/qt-5/qtsvg-index.html) in **qtjambi-svg-5.15.jar**
* [QtTextToSpeech](https://doc.qt.io/qt-5/qtspeech-index.html) in **qtjambi-texttospeech-5.15.jar**
* [QtWebChannel](https://doc.qt.io/qt-5/qtwebchannel-index.html) in **qtjambi-webchannel-5.15.jar**
* [QtWebEngine](https://doc.qt.io/qt-5/qtwebengine-index.html) in **qtjambi-webengine-5.15.jar**
* [QtWebEngineCore](https://doc.qt.io/qt-5/qtwebengine-index.html) in **qtjambi-webenginecore-5.15.jar**
* [QtWebEngineWidgets](https://doc.qt.io/qt-5/qtwebengine-index.html) in **qtjambi-webenginewidgets-5.15.jar**
* [QtWebSockets](https://doc.qt.io/qt-5/qtwebsockets-index.html) in **qtjambi-websockets-5.15.jar**
* [QtWebView](https://doc.qt.io/qt-5/qtwebview-index.html) in **qtjambi-webview-5.15.jar**
* [QtXml](https://doc.qt.io/qt-5/qtxml-index.html) in **qtjambi-xml-5.15.jar**
* [QtXmlPatterns](https://doc.qt.io/qt-5/qtxmlpatterns-index.html) in **qtjambi-xmlpatterns-5.15.jar**
* [QtCharts](https://doc.qt.io/qt-5/qtcharts-index.html) in **qtjambi-charts-5.15.jar**
* [QtDataVisualization](https://doc.qt.io/qt-5/qtdatavisualization-index.html) in **qtjambi-datavisualization-5.15.jar**
* [QtQuick3D](https://doc.qt.io/qt-5/qtquick3d-index.html) in **qtjambi-quick3d-5.15.jar**
* [QtDesigner](https://doc.qt.io/qt-5/qtdesigner-manual.html) in **qtjambi-designer-5.15.jar**

## Platform Dependent Features

* [QtMacExtras](https://doc.qt.io/qt-5/qtmacextras-index.html) in **qtjambi-macextras-5.15.jar**
* [QtWinExtras](https://doc.qt.io/qt-5/qtwinextras-index.html) in **qtjambi-winextras-5.15.jar**
* [QtX11Extras](https://doc.qt.io/qt-5/qtx11extras-index.html) in **qtjambi-x11extras-5.15.jar**

## Qt3D

* [Qt3DCore](https://doc.qt.io/qt-5/qt3d-index.html) in **qtjambi-qt3dcore-5.15.jar**
* [Qt3DRender](https://doc.qt.io/qt-5/qt3d-index.html) in **qtjambi-qt3drender-5.15.jar**
* [Qt3DAnimation](https://doc.qt.io/qt-5/qt3d-index.html) in **qtjambi-qt3danimation-5.15.jar**
* [Qt3DExtras](https://doc.qt.io/qt-5/qt3d-index.html) in **qtjambi-qt3dextras-5.15.jar**
* [Qt3DInput](https://doc.qt.io/qt-5/qt3d-index.html) in **qtjambi-qt3dinput-5.15.jar**
* [Qt3DLogic](https://doc.qt.io/qt-5/qt3d-index.html) in **qtjambi-qt3dlogic-5.15.jar**
* [Qt3DQuick](https://doc.qt.io/qt-5/qt3d-index.html) in **qtjambi-qt3dquick-5.15.jar**
* [Qt3DQuickExtras](https://doc.qt.io/qt-5/qt3d-index.html) in **qtjambi-qt3dquickextras-5.15.jar**
* [Qt3DQuickScene3D](https://doc.qt.io/qt-5/qt3d-index.html) in **qtjambi-qt3dquickscene2d-5.15.jar**

# Qt6 Modules

Following **Qt6** modules are available in QtJambi:

## Qt Essentials

* [QtCore](https://doc.qt.io/qt-6/qtcore-index.html), [QtGui](https://doc.qt.io/qt-6/qtgui-index.html) and [QtWidgets](https://doc.qt.io/qt-6/qtwidgets-index.html) in **qtjambi-6.0.jar**
* [QtDBus](https://doc.qt.io/qt-6/qtdbus-index.html) in **qtjambi-dbus-6.0.jar**
* [QtNetwork](https://doc.qt.io/qt-6/qtnetwork-index.html) in **qtjambi-network-6.0.jar**
* [QtQml](https://doc.qt.io/qt-6/qtqml-index.html) in **qtjambi-qml-6.0.jar**
* [QtQuick](https://doc.qt.io/qt-6/qtquick-index.html) in **qtjambi-quick-6.0.jar**
* [QtQuickControls2](https://doc.qt.io/qt-6/qtquickcontrols-index.html) in **qtjambi-quickcontrols-6.0.jar**
* [QtTest](https://doc.qt.io/qt-6/qttest-index.html) in **qtjambi-test-6.0.jar**

## Qt Add-Ons

* [QtConcurrent](https://doc.qt.io/qt-6/qtconcurrent-index.html) in **qtjambi-concurrent-6.0.jar**
* [QtHelp](https://doc.qt.io/qt-6/qthelp-index.html) in **qtjambi-help-6.0.jar**
* [QtOpenGL](https://doc.qt.io/qt-6/qtopengl-index.html) in **qtjambi-opengl-6.0.jar**
* [QtOpenGLWidgets](https://doc.qt.io/qt-6/qtopenglwidgets-module.html) in **qtjambi-openglwidgets-6.0.jar**
* [QtPrintSupport](https://doc.qt.io/qt-6/qtprintsupport-index.html) in **qtjambi-printsupport-6.0.jar**
* [QtQuick3D](https://doc.qt.io/qt-6/qtquick3d-index.html) in **qtjambi-quick3d-6.0.jar**
* [QtQuickWidgets](https://doc.qt.io/qt-6/qtquickwidgets-module.html) in **qtjambi-quickwidgets-6.0.jar**
* [QtSql](https://doc.qt.io/qt-6/qtsql-index.html) in **qtjambi-sql-6.0.jar**
* [QtSvg](https://doc.qt.io/qt-6/qtsvg-index.html) in **qtjambi-svg-6.0.jar**
* [QtUITools](https://doc.qt.io/qt-6/qtuitools-index.html) in **qtjambi-uitools-6.0.jar**
* [QtXml](https://doc.qt.io/qt-6/qtxml-index.html) in **qtjambi-xml-6.0.jar**
* [QtNetworkAuth](https://doc.qt.io/qt-6/qtnetworkauth-index.html) in **qtjambi-networkauth-6.0.jar**
* [QtDesigner](https://doc.qt.io/qt-6/qtdesigner-manual.html) in **qtjambi-designer-6.0.jar**

## Qt3D

* [Qt3DCore](https://doc.qt.io/qt-6/qt3d-index.html) in **qtjambi-qt3dcore-6.0.jar**
* [Qt3DRender](https://doc.qt.io/qt-6/qt3d-index.html) in **qtjambi-qt3drender-6.0.jar**
* [Qt3DAnimation](https://doc.qt.io/qt-6/qt3d-index.html) in **qtjambi-qt3danimation-6.0.jar**
* [Qt3DExtras](https://doc.qt.io/qt-6/qt3d-index.html) in **qtjambi-qt3dextras-6.0.jar**
* [Qt3DInput](https://doc.qt.io/qt-6/qt3d-index.html) in **qtjambi-qt3dinput-6.0.jar**
* [Qt3DLogic](https://doc.qt.io/qt-6/qt3d-index.html) in **qtjambi-qt3dlogic-6.0.jar**
* [Qt3DQuick](https://doc.qt.io/qt-6/qt3d-index.html) in **qtjambi-qt3dquick-6.0.jar**
* [Qt3DQuickExtras](https://doc.qt.io/qt-6/qt3d-index.html) in **qtjambi-qt3dquickextras-6.0.jar**
* [Qt3DQuickScene3D](https://doc.qt.io/qt-6/qt3d-index.html) in **qtjambi-qt3dquickscene2d-6.0.jar**

