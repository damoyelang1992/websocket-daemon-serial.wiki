## Introduction
python-websocket-daemon is a desktop application that allows you to control, flash, and talk to your local Arduino (and other serial) devices over a browser. It uses websockets to communicate with the browser, and allows you to do the following:
* install the Arduino drivers on Windows
* install the FTDI drivers on OS X (needed for Arduino Duemilanove and older)
* set the correct permissions on Linux
* flash a device using avrdude
* communicate with a Serial (or virtual serial over USB) device over the web

The application listens to Websocket connections on ports 9000 and 9001, so make sure those are unused. If the sockets are already used, the app will exit. By extension, you *cannot* have two versions of the application running simultaneously.

### Driver Installation
#### Windows
The application bundles the Arduino drivers (from the Arduino IDE v1.0.5), which are necessary drivers for Windows XP through 8, and we install them automatically with marginally no input from the user, during the installation of the application itself. 

#### Mac OS X
The application allows you to install the OS X drivers upon request. Just send the driver installation message and it will show a pop-up window (requesting root permissions for the installation), and then proceed to install the necessary drivers in realtime.

### Linux Permissions (prototype stage)
In order to access the serial devices on Linux, the user needs to be in the same group as the owner of the serial ports (usually `dialout`). That is checked in the driver checking phase for Linux, and is fixed in the driver installation phase. It also requires the GUI session to be restarted, which is easily accomplished with the user logging out and back in from their computer.

### Checking Prerequisites
The application also allows you to check if all the prerequisites have been taken care of. It will check if the necessary drivers are installed for Windows & OS X, and will also make sure that the user has the correct permissions on Linux.

### Flashing
The application is using avrdude to flash any Arduino (and in fact, and compatible AVR device). See the API section for more information.

### Serial Monitor
Port 9001 is used for SerialMonitor-like communication, over Websockets. We call this WebSerial (and there is also an Arduino library for network-enabled Arduinos that is compatible with the protocol). The connection is established by sending a message on port 9000 with the serial device and baudrate to be used, and then opening a connection to port 9001. The application will start listening to the serial port and forward any data to the client who's connected on 9001. It will also forward any data received in port 9001 to the serial port.

Last but not least, there is a heartbeat message sent every second which keeps the websocket connection from going into sleep.

## Source Files
The source itself rests in two files:
* myserver.py
* mywinserver.py

The first one is a command-line app for Windows, OSX and Linux. The second one is largely the same (and these will be merged in later versions), but with the necessary changes to run as a Windows Service, which allows the application to run in the background. On OS X and Windows, you can run `python myserver.py` to run the app. If you want to test the Windows Service version, you will need to install the app by running `python mywinserver.py install`, and then run it using `python mywinserver.py start`. See the code for more info.

## Making an executable binary
We're using `py2exe` and `py2app` to build self-sustained binaries for Windows and OS X respectively. This allows us to distribute the app as a native application for each platform, without worrying about python versions or using different codebases.

### py2exe
There are two py2exe scripts, `setup.py` and `setup-old.py`. The first one build the Windows Service app (mywinserver), and the second one builds the windows standalone command-line app (myserver). You build the application by running `python script-name.py py2exe`.

### py2app
The py2app script is aptly named `setup-py2app.py`. To build the OS X application, just run `python setup-py2app.py py2app`. Oh the simplicity!

## Windows Installer 
We're using NSIS to create an installer (and uninstaller) for Windows. The code can be found at `installer_script.nsi`. It installs the Windows executable and bundled files in `C:\Program Files\codebender` (or `C:\Program Files (x86)\codebender` on 64-bit Windows), runs the driver installer for the Arduino drivers in the background, and also installs the necessary .dll files on Windows XP.

### Windows Driver installation
You can find the driver installers (dpinst-x86.exe and dpinst-amd64.exe) in the drivers/Windows folders. The installer just runs the proper one in the background (with the `/sw` flag) and waits for the driver installation to finish before continuing.

### Windows XP caveats
The py2exe executable includes the Python 2.7 executable in order to run, which needs the Visual C++ runtimes to work. Some machines (i.e. Windows XP) may not have the necessary .dlls installed by default, so we need to add these. We can't bundle the .dlls either, because we don't have a Microsoft Visual Studio license required for that.

A workaround is to run the Microsoft Visual C++ Runtime installer, which adds these .dlls to our system. So the installer checks if the OS is Windows XP and then runs the installer in silent mode if so.

## Testing
You can open `myclient.html` to test the application. It's a static HTML+JS page that allows you to connect to the application and try all the operations.

## API Documentation
See the `API Documentation` page.