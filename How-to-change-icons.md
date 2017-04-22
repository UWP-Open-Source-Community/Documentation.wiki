# Starting directory

This guide assume you already converted the desktop app and you already have a directory with the following files/subdirectory:

-PackageFiles

-*.pfx

You can see an example in this image:

[[https://github.com/UWP-Open-Source-Community/Documentation/blob/master/Images/change_icon_01.PNG]]

# Preparing the batch file

Download this [pack.bat](https://github.com/UWP-Open-Source-Community/Documentation/blob/master/DesktopBridge/pack.bat) file and put it in the directory containing .pfx and PackageFiles.

[[https://github.com/UWP-Open-Source-Community/Documentation/blob/master/Images/change_icon_02.PNG]]

Open the .bat file using notepad and make the following changes:
1. Replace {application-name} with the actual name of your app
2. Replace {windows-kits-path} with the path where you have makeappx.exe and signtool.exe. The path should be something like C:\Program Files (x86)\Windows Kits\10\bin\x64\, but you have to check because could be different on each machine.

     _**if you cannot find it, make sure Windows10 SDK is installed on your machine**_
3. Replace {cert-name} with the actual name of your certificate

At the end your pack.bat file should look like this:

[[https://github.com/UWP-Open-Source-Community/Documentation/blob/master/Images/change_icon_03.PNG]]

# Change the png files

Go in PackageFiles/Assets directory and modify the three images you see:

[[https://github.com/UWP-Open-Source-Community/Documentation/blob/master/Images/change_icon_04.PNG]]

# Set a transparent background for live tile

1. Locate the AppxManifest.xml in the PackageFolder
2. Open it with notepad or Visual Studio
3. Locate the following line and change the value of the BackgroundColor to transparent like you can see in the picture below:

[[https://github.com/UWP-Open-Source-Community/Documentation/blob/master/Images/change_icon_05.PNG]]

# Repackage the application

Now you can simply double-click on your pack.bat file and you will get a new appx with the correct icons.

[[https://github.com/UWP-Open-Source-Community/Documentation/blob/master/Images/change_icon_06a.PNG]]
[[https://github.com/UWP-Open-Source-Community/Documentation/blob/master/Images/change_icon_06b.PNG]]



