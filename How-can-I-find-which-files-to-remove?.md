Searching for all files installed and created by the Application can be very hard.

If you want to create a new label, it is our advise to try to be as complete as possible, but don't underestimate yourself.
With some common sense and tips on this page you will probably find the majority of the files.

You better help the community with a label that removes 90% of the files, where others can help the community to improve uninstaller, than leave the uninstaller project with less labels.

# Files installed by the installer
Investigate the installer of the original app.

Installers that are of the type **.DMG** where you copy a .app folder to `/Applications` are easy: just that .app

Installers that are of the type **.PKG** have a set of files that are installed inside the .pkg or the receipts that is stored on your Mac. 
You can investigate this with the `pkgutil` command.
If you have installed the pkg, you can find the installed files from the receipts using the identifier of the installed app.

Example:
> `pkgutil --files org.mozilla.firefox`

If you have not (yet) installed the .pkg, use this command:
> `pkgutil --payload-files ~/Downloads/Firefox.pkg`

This is NOT everything, some .pkg files have **(post install)scripts**  that create files and/or folders.
Expanding these from the command line is not a straightforward task, you have to use `pkgutil --expand ` and other commands.

We recommend two graphical tools [Suspicious Package](https://mothersruin.com/software/SuspiciousPackage/) from Mothers Ruin Software of [Pacifist](https://www.charlessoft.com) from CharlesSoftware

# Files created by the App when used
Typically Apps will create files and folders at first launch.
Typical examples are preference files, caches, and possibly `Application Support` files in the `/Library/` or `~/Library/` folders or more.
You can trace these manually in several ways:
### Use common sense 
Look for files with the identifier of the app in the usual places:
* `~/Library/Preferences/`
* `~/Library/Application Support/`
* `/Library/Application Support/`
* `/Library/LaunchDaemons/`
* `/Library/LaunchAgents/`
* `~/Library/Saved Application State/`
* etc

### Search for folders with the app name or identifier
Usually apps will create folders with the app name or identifier. Off-course there are exceptions.

Try the `find` command like this:

> `find ~/Library/ -iname "*firefox*" -type d -print `

(search in my home Library folder, for (case-**i**nsensitive)**name** that contains firefox , of type **D**irectory and print this to your terminal)

This command may take several minutes to complete. Use the `man find` page to read more help on using the `find` command

### Use a tool to track all files created at (first) use
Users of JAMF Pro will know [**Jamf Composer**](https://www.jamf.com/products/jamf-composer/) which can use [snapshots](https://learn.jamf.com/en-US/bundle/composer-user-guide-current/page/Taking_Snapshots.html) or [Monitoring the filesystem](https://learn.jamf.com/en-US/bundle/composer-user-guide-current/page/Monitoring_the_File_System.html)

[**FSMonitor**](https://fsmonitor.com) that has a free 14 day trial available and some good [documentation](https://fsmonitor.com/Documentation/).

[**AppZapper**](https://www.appzapper.com/) 'the uninstaller Apple forgot' 5 'zaps' are free.

If you have **Xcode**, that has the **Instruments** tool included which can [monitor file events](https://help.apple.com/instruments/mac/11.0/index.html?localePath=en.lproj#/dev6983c7c4) for a specific app.

Keep in mind that some files or folders will only be created by an app in specific situations; like looking for updates, installing app extensions, configuring plug-ins, etc.

**Activity Monitor**
Activity Monitor can track all open files for any process. 
<img width="969" alt="firefox-open-files" src="https://github.com/user-attachments/assets/34017a62-6022-41d1-b8bb-d514b7d3408f">
Most files are shared resources you should NOT remove with uninstaller (example: fonts) but you may find unexpected files or locations with Activity Montori.


