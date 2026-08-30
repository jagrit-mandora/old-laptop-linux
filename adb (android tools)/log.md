23-08-2026

decided to use adb to debloat the phone.

used sudo apt install android-tools-adb, adb shell pm uninstall/install/disable-user --user 0 com.package

,adb logcat, adb shell pm clear com.package.name    

,adb shell am force-stop com.package.name    

,adb shell pm grant/revoke com.package.name android.permission.X

.

problem faced in identifying the bloat and system essential apps . learned about UAd-nd(universal android debloater) it is a gui tool that segrigates all the packages 

in diff categories

30-08-2026

tried tools like uad and system purifier. these tools allowed and made it easy to unistall or disable unwanted sevices
the system purifier goes further in its recomendation and allow you to unistall google play service rather than asking for permission like uad. farely simple to install just go to github page and install the necessary programs. farely simple and usefull gui applications to debloat the android phone. 

but for sure the control and capability of raw adb is better in my opinion.



