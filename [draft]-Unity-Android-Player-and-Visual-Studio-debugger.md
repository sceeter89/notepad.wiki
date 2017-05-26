It's quite obvious how to use Visual Studio debugger attached to running Unity Editor instance. However less obvious thing is how to attach VS debugger to Unity Player running on remote Android device. Following steps were tested on Windows 10 + Visual Studio 2015 + Unity 5.5.3.

First - make sure your device is connected via USB to PC.

Next thing to do is to connect Android device to PC via WiFi:
1. `adb tcpip 5555`
1. Find out device's IP Address
1. `adb connect <ip address>`
1. Make sure device is connected properly: `adb devices`

Next open Unity project, go to `Build settings...`, switch to *Android* platform, make sure _Development build_ and _Script debugging_ checkboxes are checked and click *Build and run...*.

You should notice that Unity is uploading APK to device via it's IP address:

[[https://github.com/sceeter89/notepad/blob/master/graphics/debugging_unity3d_vs2015_1.png|alt=Uploading app via Unity Editor]]

Once this is ready switch to Visual Studio and open menu _Debug > Attach Unity Debbuger_. Now you should see two entries instead of one. Simply select row related to device and you're ready to go.

Sources:
* https://docs.unity3d.com/Manual/AttachingMonoDevelopDebuggerToAnAndroidDevice.html
* http://answers.unity3d.com/questions/1042173/debug-android-with-visual-studio-tools-for-unity.html