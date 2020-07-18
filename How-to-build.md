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