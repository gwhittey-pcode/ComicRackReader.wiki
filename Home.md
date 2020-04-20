[Latest Version 1.2.2](https://github.com/gwhittey-pcode/ComicRackReader/releases/latest)

So I wrote a little app for my own use to read comics on tablet that is served up by comicrack. I was working on making it better for public 6 months ago but due to health issues and then a fire I had to wait till now to finish it. So here it is I have compiled it for windows32/64 and hope an Android version. The android version works on my Samsung Tab 2 running LineageOS 14 which is Android 7.1.2 it runs it but since tab is old it very slow for me anyway as made this mainly for a windows tablet. iOS version if people want one I can work on it, I don't ahve iPad so have to set up emulator to test it and also work on compiling it as never done it for iOS before.

[***Latest Version 1.2.2***](https://github.com/gwhittey-pcode/ComicRackReader/releases/latest)

&#x200B;

[Discord Link](https://discord.gg/gX7mYF) If need help I kinda new at this whole public using my software so I am sure I suck at explaining it.

Also need comicrack plugin from [ComicRackAPIServer Plugin](https://github.com/gwhittey-pcode/ComicRackAPIServer/releases/download/1.46.3/ComicRackAPIServer1.46.3.crplugin)This plugin is based off [ComicRackWeb by adamhathcock](https://github.com/adamhathcock/ComicRackWeb)

With this [ComicRackAPIServer](https://github.com/gwhittey-pcode/ComicRackAPIServer/releases/download/1.46.3/ComicRackAPIServer1.46.3.crplugin) plugin Note that on Windows hosts a HttpListenerException may be thrown with an Access Denied message. To resolve this the URL has to be added to the ACL.

On Windows Vista/Server 2008 or later, execute the following in PowerShell or CMD running as administrator:

    netsh http add urlacl url=http://+:8080/ user=DOMAIN\username

Replace DOMAIN\\username with your domain and username or your computer name and username if you are not joined to a domain. See [http://msdn.microsoft.com/en-us/library/ms733768.aspx](http://msdn.microsoft.com/en-us/library/ms733768.aspx) for more information. You can find the user with whoami command.

You can remove the urlacl using the following command.

    netsh http delete urlacl url=http://+:8080/

Also the port may need to be opened on the machine / firewall to allow access to the service.

Once you have plugin running make a user and Hit start.Fire up ComicReaderApp and hit "Open Login" Button. And Login Popup should come up. Then enter in your info and should see "Login Successful API key saved" and login should close. Close App and reopen it  (bug I have to fix where not using url right unless reload the app). Then either hit the "Open ComicRackAPIServer ReadingLists" Button or click icon below.

This will Take you to  ComicRackLists. This lists all your reading lists and folders from Left side of the ComicRack. Click On Reading List to be taken to cover view of the ReadingList. If it is large amount of comics give it time when opening a reading list for first time to grab and store the comic info. On this page click on cover to open it in reader. You can also long press on cover to get a popup menu that can open comic or set the Read/Unread state of this comic(This will then be stored back in ComicRack if have option enabled on plugin Misc tab)

Above the Cover Icons are 4 icons, A gear the first one is to open sync settings. Settings are similar to how ComicRack sync worked. Optimize Size Check Box if set will encode pictures in the cbr/cbz file into webp files. This can take awhile depending on your computer. If left unchecked it will just download the unaltered cbz file. Once save the settings just hit Sync icon 2nd one over next to the Gear looks like two curved arrows. This will begin the sync. And hit it when ever want to sync the reading list. To view the comics you have sync need to go to the Local reading Lists screen.

&#x200B;

&#x200B;

&#x200B;

&#x200B;