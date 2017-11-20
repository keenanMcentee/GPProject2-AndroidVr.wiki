## Requirements: 
### CMake: 
-Download link: https://cmake.org/files/v3.8/cmake-3.8.0-win64-x64.msi
	
	Make sure to select "add PATH for all users"
### MinGW 
-Download link: https://downloads.sourceforge.net/project/mingw/Installer/mingw-get-setup.exe?r=https%3A%2F%2Fsourceforge.net%2Fprojects%2Fmingw%2Ffiles%2F&ts=1493139800&use_mirror=vorboss

	During instalation make sure to select all of options in "Basic setup" and then 
	click "instalation" tab and from there "apply changes".

        Make sure to add MinGW to your path environmental variables. You can do this by running the command
        "set PATH=%PATH%;C:\MinGW\bin" in command prompt.

        The winuser.h in MinGW is broken with the current build so we need to fix this.
        you can fix this by going to "C:\MinGW\include" and editing the "winuser.h" file.
        Replace the code in here with the code here [https://pastebin.com/raw/tdATnfWH](https://pastebin.com/raw/tdATnfWH)
### GnuWin 
-Download link: https://downloads.sourceforge.net/project/gnuwin32/make/3.81/make-3.81.exe?r=https%3A%2F%2Fsourceforge.net%2Fprojects%2Fgnuwin32%2Ffiles%2Fmake%2F3.81%2Fmake-3.81.exe%2Fdownload%3Fuse_mirror%3Dnetcologne%26download%3D&ts=1493141518&use_mirror=kent
	
	When installed, make sure to add  "C:\Program Files (x86)\GnuWin32\bin" to our PATH environmental variable. 
### Git 
-Download link: https://github.com/git-for-windows/git/releases/download/v2.12.2.windows.2/Git-2.12.2.2-64-bit.exe

	Make sure to enable selection for  "Git bash" during the instalation.
### CodeWorks For Android: 
Registration: https://developer.nvidia.com/programs/gamedev/register

Download: https://developer.nvidia.com/gameworksdownload#?dn=codeworks-for-android-1r6
	
	Instalation: Make sure to follow the wizard, it will install Android SDK, Android NDK, Apache Ant, etc.
        When you come to the screen with options on what to install, make sure to only select:
            -Android SDK Base
            -Android Platform Tools
            -Android Build Tools
            -Android SDK Platform (From at least 1 android version/API)
            -Android SDK Support Library
            -Android SDK Support Repository Library
            -Android NDK
            -Java SDK
            -Apache Ant
            -Gradle
            -USB Driver
	Make sure to make an environmental variable called "ANDROID_NDK" set to "C:/NVPACK/android-ndk-r12b"

![](http://imgur.com/a/QHALj)

## SETTING UP SFML
* First clone the sfml project using the following git command:
`git clone https://github.com/SFML/SFML.git SFML`
* Now go to the cloned directory and inside the "SFML" folder, make a new folder called "build".
* Inside the "build" folder we want to make another folder called "armeabi-v7a".
* Inside the "armeabi-v7a" folder, open your console in this directory. (hold left-shift and right click, from the menu select "open command window here"
* Now invoke CMake. Make sure to pass all parameters:
`cmake -G "MinGW Makefiles" -DANDROID_STL=stlport_shared -DANDROID_STL=c++_shared -DANDROID_ABI=armeabi-v7a -DCMAKE_TOOLCHAIN_FILE=../../cmake/toolchains/android.toolchain.cmake ../..`

* next run the command:
	`make && make install`

## Building and Executing the Android Example
* Go to the root of the SFML directory and then go in to  `SFML\examples\android`

* In here open your command window again (left shift  + right click) and then run the following commands:
`android update project --path . --target 1`
`ndk-build`
`ant debug `
* Once succesfully run the apk file can be found in the "bin" folder under the name "NativeActivity-debug.apk"

If you have an android device connected you can also run the following command to install directly on to your device and launch it: 

`adb -d install -r bin/NativeActivity-debug.apk  && adb shell am start -a android.intent.action.MAIN -n com.example.sfml/android.app.NativeActivity`![](http://imgur.com/a/QHALj)