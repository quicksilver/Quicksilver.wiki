# Installation

The current version of Quicksilver supports OS X 10.6+ and and requires an Intel processor. Previous versions are available for older versions of OS X and PPC hardware, but this manual assumes Quicksilver 1.0 running on OS X 10.8 or later.

Download Quicksilver from the web site http://qsapp.com/. Open the .dmg file and it will mount the Quicksilver volume and open a Finder window showing Quicksilver.app. Drag it someplace to install a copy such as the Applications folder. Then unmount the volume (by dragging it to the trash) and delete the .dmg file.

Double-click Quicksilver.app to start it. When run the first time a setup process is run. It can be rerun later with the Run Setup button in the Application Preferences. After a welcome screen and a license screen, Quicksilver will scan your computer for applications and based on what applications it finds, will recommend plugins to install. Check the plugins for all the applications you use regularly and click Continue. 

If you install Contacts, the system will ask if you want to give Quicksilver access to your Contacts, click OK.

On the next screen choose the HotKey to activate the Quicksilver command window. The default is `⌃-space` though `⌘-space` is a common alternative (it's the default for Spotlight but this can be changed at the bottom of the Spotlight System Preferences). There's also a choice to configure how often Quicksilver will update its catalog. The default is 10 minutes which is a reasonable choice.

This is followed by some basic usage instructions and then the Setup closes and a Quicksilver command window (using the primer interface) appears. Quicksilver is ready to find an object and perform an action on it. Note, while Quicksilver is running, there is typically no menu for it, no Dock icon and no indication it’s there aside from the command window when activated with the HotKey.

The Quicksilver.app is usually installed in /Applications/ or ~/Applications/. Like most OS X applications Quicksilver stores its configuration information in the user's ~/Library folder. As of 10.8, OS X hides this folder from the Finder by default. The Quicksilver action Make Visible from the File Attributes Plugin can be used to let the Finder show it. When first used, the following per user files and folders are created:

- ~/Library/Application Support/Quicksilver/
    - Actions.plist - list of installed actions
    - Catalog.plist - the configured catalog sources
    - Mnemonics.plist - learned inputs, defaults and abbreviations
    - PlugIns.plist - the list of available plugins and how they are configured
    - Triggers.plist - the configured triggers
    - PlugIns/ - installed plugins
    - Shelves/ - where items on the Shelf and clipboards are stored
    - Actions/ - add scripts here that implement actions
    - Templates/ - not installed but create this folder to use with the Make New… action
- ~/Library/Preferences/com.blacktree.Quicksilver.plist - various preferences and internal state
- ~/Library/Caches/Quicksilver/ - various state including indexes in binary files
- ~/Library/Caches/com.blacktree.Quicksilver/ - various state in binary files

It can also be useful to move or rename these while troubleshooting a problem. If plugins are not installing sometimes the permissions of ~/Library/Application Support/Quicksilver/ and the PlugIns folder inside it are wrong. If the owner is System, change it to your user account and restart Quicksilver.

When Quicksilver starts it contacts qs0.qsapp.com to check for new versions. A security program like Little Snitch that monitors outgoing network connections might warn about this. It’s perfectly normal and benign.

## Uninstall

Most of the time on OS X uninstall is done by just moving the application's .app file to the trash. This does leave configuration files such as those listed above around. This means if Quicksilver is installed again, the configuration is restored. The above files are typically not very large but to remove all remnants of Quicksilver use the Uninstall Quicksilver button in the Application preferences, or remove the above files and folders. 
