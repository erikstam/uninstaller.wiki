Searching for all files installed and created by the Application can be very hard.

If you want to create a new label, it is our advise to try to be as complete as possible, but don't underestimate yourself.
With some common sense and tips on this page you will probably find the majority of the files.

You better help the community with a label that removes 90% of the files, where others can help the community to improve uninstaller, than leave the uninstaller project with less labels.

# Files installed by the installer
Investigate the installer of the original app.
Installers that are of the type **.DMG** where you copy a .app folder to `/Applications` are easy: just that .app

Installers that are of the type **.pkg** have a set of files that are installed inside the .pkg or the receipts that is stored on your Mac. 
You can investigate this with the `pkgutil` command.
If you have installed the pkg, you can find the installed files from the receipts using the identifier of the installed app.
Example:
`pkgutil --files org.mozilla.firefox`
If you have not (yet) installed the .pkg, use this command:
`pkgutil --payload-files ~/Downloads/Firefox.pkg`

This is NOT everything, some .pkg files have **(post install)scripts**  that create files and/or folders.
Expanding these from the command line is not a straightforward task, you have to use `pkgutil --expand ` and other commands.
We recommend the graphical tool [Suspicious Package](https://mothersruin.com/software/SuspiciousPackage/) from Mothers Ruin Software.

# Files created by the App when used
Typically Apps will create files and folders at first launch.
Typical examples are preference files, caches, and possibly `Application Support` files in the `/Library/` or `~/Library/` folders or more.
You can trace these manually in several ways:
* use common sense : look for files with the identifier of the app in the usual places:
 | `~/Library/Preferences/`
 | `~/Library/Application Support/`
 | `/Library/Application Support/`
 | `/Library/LaunchDaemons/`
 | `/Library/LaunchAgents/`

