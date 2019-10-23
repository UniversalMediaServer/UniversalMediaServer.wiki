## Table of Contents

- [Build instructions](#build-instructions)
- [Short instructions](#short-instructions)
- [Full instructions](#full-instructions)
	- [1. Download and install the Java 8 JDK](#1-download-and-install-the-java-8-jdk)
		- [Windows](#windows)
		- [Linux](#linux)
		- [macOS](#macos)
	- [2. Download and install Git](#2-download-and-install-git)
		- [Windows](#windows-1)
		- [Linux](#linux-1)
		- [macOS](#macos-1)
	- [3. Download and extract Maven](#3-download-and-extract-maven)
		- [Windows](#windows-2)
		- [Linux](#linux-2)
		- [Mac OS X](#macos-2)
	- [4. Set environment variables](#4-set-environment-variables)
		- [Windows](#windows-3)
		- [Linux](#linux-3)
		- [Mac OS X](#macos-3)
	- [5. Download the UMS source code](#5-download-the-UMS-source-code)
	- [6. Resolve and install external libraries](#6-resolve-and-install-external-libraries)
	- [7. Update to the latest source (optional)](#7-update-to-the-latest-source-optional)
	- [8. Compile the latest version of UMS](#8-compile-the-latest-version-of-UMS)
	- [Automatic builds](#automatic-builds)
		- [Windows](#windows-4)
		- [Linux, macOS &c.](#linux-macos-&c)
- [Cross-compilation](#cross-compilation)
	- [Building the Windows binaries](#building-the-windows-binaries)
		- [On Linux](#on-linux)
		- [On macOS](#on-macos)
	- [Building the Linux tarball](#building-the-linux-tarball)
		- [On Windows](#on-windows)
		- [On macOS](#on-macos-1)
	- [Building the macOS DMG file](#building-the-macos-dmg-file)
- [Instructions for developers](#instructions-for-developers)

# Build instructions

The latest release of Universal Media Server can be downloaded from: http://www.universalmediaserver.com/

This document describes how to build Universal Media Server from the source files.
The following software packages are required:

* The Java JDK (the JRE is not enough). Because of the issues with Java 8+ versions the JDK 8 is recommended
* Git
* Maven
* External libraries

Read the [Full instructions](#full-instructions) section for a complete explanation of how to
install all required software and how to build UMS for each operating system.

# Short instructions

If all required software packages are installed, the following commands will
download the latest sources and build UMS:

    git clone git://github.com/universalmediaserver/universalmediaserver.git
    cd universalmediaserver
    mvn package -P PACKAGENAME

Where `PACKAGENAME` is the name of the target operating system: `windows`, `macos` or `linux`.

The result will be built in the "target" directory:

* Windows: `UMS-setup.exe`
* Linux: `UMS-linux-generic-x.xx.x.tar.gz`
* Mac OS X: `UMS-setup-macosx-x.xx.x.tar.gz`

# Full instructions

First all required software has to be installed:

## 1. Download and install the Java 8 JDK

Note: the JRE is not enough, and versions higher than Java 8 are not recommended.

### Windows

See http://www.oracle.com/technetwork/java/javase/downloads/index.html

Choose the version 8 because of the issues related to the higher Java versions. Be sure to remember the install location.

### Linux

    sudo apt-get install openjdk-8-jdk

### Mac OS X

Either download and install from Oracle at http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html, or install using brew cask (`brew tap caskroom/cask`):

    brew cask install java8

## 2. Download and install Git

### Windows

See https://git-for-windows.github.io/

For the "Adjusting your PATH environment" section,
select "Run Git from the Windows Command Prompt".

For the "Configuring the line ending conversions" section,
select "Checkout Windows-style, commit Unix-style line endings".

### Linux

    sudo apt-get install git-core git-gui git-doc

### Mac OS X

See http://git-scm.com/

If you are using brew (http://mxcl.github.com/homebrew/) you just have
to do:

    brew install git

## 3. Download and extract Maven

### Windows

See https://maven.apache.org/download.html

### Linux

    sudo apt-get install maven3

### Mac OS X

Either download and install from https://maven.apache.org/download.html, or install using brew:

     brew install maven

## 4. Set environment variables

### Windows

Create new variables or append the value if the variable already exists:

* Level: System, variable: `JAVA_HOME`, value: JDK install location
* Level: User, variable `M2_HOME`, value: Maven extract location
* Level: User, variable `M2`, value: `%M2_HOME%\bin`
* Level: User, variable `PATH`, value `%M2%`

### Linux

Nothing to do.

### macOS

Nothing to do.

## 5. Download the UMS source code

    git clone git://github.com/universalmediaserver/universalmediaserver.git
    cd universalmediaserver

## 6. Resolve and install external libraries

This is needed by the build process:

    mvn external:install

At this point all required software packages are present.
UMS is now ready to be built.

## 7. Update to the latest source (optional)

    git pull

## 8. Compile the latest version of UMS

    mvn package -P PACKAGENAME

Where `PACKAGENAME` is the name of the target operating system: `windows`, `macos` or `linux`.

You can also specify an optional flag if you want to skip downloading binaries, which can be useful to speed up build time, particularly on Windows and Linux:

    mvn package -P PACKAGENAME -Doffline=true

The resulting binaries will be built in the "target" directory:

* Windows: `UMS-setup.exe`
* Linux:   `UMS-linux-generic-x.xx.x.tar.gz`
* macOS: `ums-x.xx.x-SNAPSHOT-distribution/Universal Media Server.app`

## Automatic builds

These last two commands can easily be automated using a script e.g.:

### Windows

    rem build-UMS.bat
    start /D universalmediaserver /wait /b git pull
    start /D universalmediaserver /wait /b mvn package

### Linux, macOS &c.

    #!/bin/sh
    # build-UMS.sh
    cd universalmediaserver
    git pull
    mvn package

# Cross-compilation

As an optional step, releases for other platforms can be built.

## Building the Windows binaries

The Windows installers (`UMS-setup.exe`) and Windows executable
(`UMS.exe`) can be built on non-Windows platforms.

First of all, you'll need to have the `makensis` binary installed. On Debian/Ubuntu,
this can be done with:

    sudo apt-get install nsis

Then the `NSISDIR` environment needs to be set to the **absolute path** to the
`nsis` directory. This can either be set per-command:

    NSISDIR=$PWD/src/main/external-resources/third-party/nsis mvn ...

\- temporarily in the current shell:

    export NSISDIR=$PWD/src/main/external-resources/third-party/nsis
    mvn ...

\- or permanently:

    # these two commands only need to be run once
    echo "export NSISDIR=$PWD/src/main/external-resources/third-party/nsis" >> ~/.bashrc
    source ~/.bashrc

    mvn...

For the sake of brevity, the following examples assume it has already been set.

The Windows installer can now be built with one of the following commands:

### On Linux

    mvn package -P system-makensis,windows

### On macOS

    mvn package -P system-makensis,windows,-macos

## Building the Linux tarball

### On Windows

    mvn package -P linux,-windows

### On macOS

    mvn package -P linux,-macos

## Building the macOS installer tarball

The macOS installer tarball can be built on any platform by specifying the "macos" profile explicity:

    mvn package -P macos

# Instructions for developers

Now that you have a build environment set up, you can start hacking on
UMS. Instructions and tips for developing/patching UMS can be found
[here](https://github.com/universalmediaserver/universalmediaserver/wiki/Development).

***
  * Top: [Home][1]

   [1]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki