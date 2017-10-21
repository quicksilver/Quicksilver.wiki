# Configuration

Quicksilver has a configuration window that provides access to the Guide, Preferences, Triggers, Catalog and Plugins. These can be accessed several ways:

1. The easiest is to activate Quicksilver (with <kbd>⌃</kbd><kbd>space</kbd>) and then use the standard shortcut <kbd>⌘</kbd><kbd>,</kbd> to bring up preferences or use one of these other shortcuts:

| Shortcut | Action |
| --- | --- |
| <kbd>⌘</kbd><kbd>?</kbd> | Open Guide |
| <kbd>⌘</kbd><kbd>,</kbd> | Open Preferences |
| <kbd>⌘</kbd><kbd>;</kbd> | Open Catalog |
| <kbd>⌘</kbd><kbd>’</kbd> | Open Triggers |
| <kbd>⌘</kbd><kbd>”</kbd> | Open Plugins |

2. In the main command window select one of the Internal Commands: Show Guide, Show Preferences, Show Trigger Preferences, QS Catalog Preferences, Show Plugin Preferences and use the Run action.

3. Click the Quicksilver dock icon and Quicksilver's menu appears, look unde Quicksilver.

4. If the menu bar icon is enabled, a menu is available by clicking on it

5. Right-click the Quicksilver icon in the Dock.

The following sections describe these preferences. First global preferences that affect how Quicksilver is activated and appears and then sections on Plugins, the Catalog, Actions, Handlers, and Notifications. Triggers are a large topic and are covered in their own entire section immediately after this one.

Configuring new Quicksilver features is usually done by installing the relevant plugin. Sometimes there are additional things to configure such as enabling new catalog sources, new actions (under Preferences, Actions) or relevant Handlers (under Preferences, Handers). Finally some plugins add their own preference panels listed in the lower left area of the Preferences window.

## Preferences

Quicksilver’s Preferences are divided into sets at the left of the window. Those listed at the top are built-in to Quicksilver and those in the bottom section are enabled by installed plugins.

The Application Preferences control the most fundamental aspects of Quicksilver as an application. Once you're hooked on Quicksilver you'll want to enable "Start at login". 

Quicksilver shows an icon in the Dock like most applications, but many people prefer to disable this. Uncheck the box to disable the Dock icon. The ⌽ symbol indicates Quicksilver must be restarted before the change will take affect. The easy way to restart is to activate Quicksilver (<kbd>⌃</kbd><kbd>space</kbd>) and then type <kbd>⌃</kbd><kbd>⌘</kbd><kbd>Q</kbd>

Without a Dock icon, Quicksilver runs as a background process. This means it won’t appear in the Dock or when switching apps with <kbd>⌘</kbd><kbd>tab</kbd> and the main Quicksilver menu will not appear while the preference window is open. I tend to keep it in the Dock so that it’s easy to restart if Quicksilver crashes (though this is less of a problem as of 1.0). 

The “Show icon in menu bar” preference puts an indicator in the top right part of the screen, some people like this, particularly if they don’t configure a Dock icon or have their Dock hidden. It provides a simplified menu to access the various configuration panes of Quicksilver. For access to the full menu options (via more sub-menus) set the option “Include access to all menu items from menu bar”. 

The next section controls if and how Quicksilver checks its website automatically for updates both for updates to Quicksilver and for all installed plugins.  It can be configured to check on launch, daily, weekly or monthly. The Check Now button will, not surprisingly, check immediately for an update. 

The three buttons at the bottom will rerun the installation setup described in the [[Installation]] section, Reset Quicksilver’s preferences, and completely Uninstall Quicksilver.

The Appearance Preferences control how Quicksilver looks. 

The command window  supports various skins or themes, known as Interfaces and installed via plugins (all of which end with the word Interface). Select the Interface to use here via the popup list showing all installed Interfaces. See the Interface section below for details.

The default interface is Primer and it shows a little more context information than other interfaces so it’s recommended for new users. The other builtin interface is Bezel interface; it's very popular and is shown throughout this manual. 

The Superfluous visual effects vary per interface but include the command window unzipping open and fading closed.

The Colors options allow further customization of the appearance of the interface and vary per interface. The column headers have tooltips showing what they represent: Background, Selection & Accents, and Text colors. Clicking on the nine colors in the grid will bring up a color picker.

The Command Preferences allows configuration of the command window’s behavior. 

The top of the pane affects how you activate Quicksilver. The Keyboard Activation is the basic way to activate Quicksilver. The default is to type <kbd>⌃</kbd><kbd>space</kbd>, though as shown a common alternative.

TODO: The shortcut is configurable in the Command Preferences Pane under Activation. Quicksilver defaulted to <kbd>⌘</kbd><kbd>space</kbd> for a long time and then in 10.4, Apple chose to use <kbd>⌘</kbd><kbd>space</kbd> for Spotllght. So Quicksilver changed its default to <kbd>⌃</kbd><kbd>space</kbd>. If you look at older posts on the Web you’ll often see <kbd>⌘</kbd><kbd>space</kbd> used to activate Quicksilver. Since I use Quicksilver a lot more often than Spotlight (and anything without <kbd>⌘</kbd> conflicts with Emacs), I use <kbd>⌘</kbd><kbd>space</kbd> for Quicksilver and <kbd>⌥</kbd><kbd>⌘</kbd><kbd>space</kbd> for Spotlight (set in the Spotlight System Preference pane of OS X). Another advantage is that many shortcuts used after activating Quicksilver use <kbd>⌘</kbd>, so using the same modifier key is easier. For example, <kbd>⌘</kbd><kbd>,</kbd> (that's <kbd>⌘</kbd><kbd>comma</kbd>) will open up Quicksilver’s Preferences (as it will in most applications). I find it easier to type <kbd>⌘</kbd><kbd>space</kbd> <kbd>⌘</kbd><kbd>,</kbd> than <kbd>⌃</kbd><kbd>space</kbd> <kbd>⌘</kbd><kbd>,</kbd> because I don’t have to change modifier keys.

“Modifier-only Activation” allows you to activate Quicksilver by single or double presses of modifier keys such as <kbd>⌃</kbd>, <kbd>⌥</kbd>, <kbd>⇧</kbd>, <kbd>⌘</kbd> or even <kbd>fn</kbd> on a laptop. Some applications can call for secure text entry and this can interfere with modifier only activation. If you use Visor and a double shift modifier isn’t working for you, open Terminal.app and in the File menu enable “Secure Keyboard Entry”. There have also been reports that Quicken Scheduler app that runs in the background as a login item to do scheduled downloads can also interfere with modifier only activation.

“Hide if pressed when already visible” affects what happens if you activate Quicksilver when it’s already active. Regardless of the setting of this option, typing esc will close the command window.

The “Alternative Services Menu Key” is how to change the shortcut assigned to the Quicksilver service Get Current Selection. The default value is <kbd>⌘</kbd><kbd>esc</kbd>, so you might want to change it if you use Front Row as described above in [[Invoking Quicksilver]].

The bottom of the Command Preferences pane affects how the results list window appears. You can specify the Row Height in pixels. A higher value will show a larger image on each row. A lower value will result in a single line per entry. The info displayed in the 2nd line for the selected entry will be shown in the bottom of the window.

Selecting “Show children split view” will split the results list vertically into two columns, the right one showing the contents of the selected item in the left one (much like the column view of the Finder). You must restart Quicksilver for changes to this setting to take effect. When first enabled you’ll only see one column, but notice the small dot in the middle of the right edge, you can click on and drag that to the left to reveal the second column.

“Show other matches” controls if the results list appears after you type into the command window immediately, after a short delay or not until you type <kbd>↓</kbd>. By virtue of Quicksilver’s matching algorithm, the spacebar isn’t particularly useful in the command window. The “Spacebar behavior” preference lets you reclaim that key to make Quicksilver a little faster to use. You can configure it to:

- Normal - literally type a space and include it in the search term
- Select Next Result - select the next result in the results list, like typing <kbd>↓</kbd>
- Jump to Argument List - change to the third pane
- Switch to Text Mode - change the current pane to text mode entry, like typing <kbd>.</kbd> or <kbd>‘</kbd>
- Show Item’s Contents - goes into the item, like typing <kbd>→</kbd> or <kbd>/</kbd>
- Quick Look - Show the selected file(s) using Quick Look
- Smart (default) - Select one of the above behaviors automatically based on context

The smart spacebar tries to be the best of all worlds and do what you probably want in any given situation. This is how it decides what to do:

- If in the second pane, select the first action that takes an argument in the third pane.
- If user is holding Shift, go to the parent (same as left arrow).
- If the object has children, show them (same as right arrow) unless it’s a text file.
- Jump to the third pane if the current action requires it. This is very useful for web searches.
- Quick Look if the object supports it.
- Switch to text mode.

Plug-ins can override the above where it makes sense. For example, iTunes tracks have children (genre, artist, and album). According to the above rules, spacebar would act like right arrow and show them, but the iTunes plug-in tells the smart spacebar to use Quick Look instead.

“Switch to text mode if no match is found” will allow you to save typing <kbd>.</kbd> or <kbd>‘</kbd> to enter text mode in a pane. “Reset search after” lets you configure how much of a pause in typing into the command will start a new search as opposed to appending to the existing search.

The Extras Preferences have some advanced options.

“Application Update Type” allows you to choose between Prerelease Candidates and Final Releases when Quicksilver checks for updates as configured in the Application Preferences. Sometimes after installation this is set to a blank value and that has been observed to cause problems, make sure it’s set to some value in the popup.

“Application reopen behavior” configures what happens if you use the Open action on an application that is already running. You can have it activate the application, show the front window or show all windows.

Since the matching algorithm is case-insensitive the shift key is available for some use in Quicksilver. If you check “Capitalize Key modifies action in command window“ then shifted letters are used to select the action, eliminating the need to tab to the second pane. Once moved to the action pane, unshifted letters don’t change the first pane, all typing counts for the second pane. If you also hold down the <kbd>⌘</kbd> key the action will be performed immediately, no need to type return. E.g., <kbd>⇧</kbd><kbd>I</kbd> selects the action for i (perhaps **IM**) while <kbd>⇧</kbd><kbd>⌘</kbd><kbd>I</kbd> performs the action for i. Use caution as it’s not always clear which action is invoked.

If you prefer concentrating on one thing at a time, check “Hide other applications when switching” so that Quicksilver will do a “Hide Others” after switching applications. You can prevent the hiding behavior by holding down the shift key when completing the command. There have been problems reported with this feature that applications no longer appear when doing <kbd>⌘</kbd><kbd>tab</kbd>.

Normally <kbd>⌘</kbd><kbd>G</kbd> will take the Finder’s selection and put it into Quicksilver. By checking the “Pull selection from front application instead of Finder” option, it will use the same mechanism as <kbd>⌘</kbd><kbd>esc</kbd> and will pull the selection from whatever the active application is. See more details at [[Invoking Quicksilver]].

Checking “Run tasks in background” will do just that. E.g., if you use the **Compress** action it does the compressing in the background allowing you to do other things with Quicksilver immediately. However as of B51 some have reported some instability from using this option. E.g., some have reported that running the **Compress** action via a trigger with this option checked causes Quicksilver to hang during the compression.

Quicksilver has a small window that shows current status known as the Task Viewer. You can bring it up by activating Quicksilver (<kbd>⌃</kbd><kbd>space</kbd>) and typing <kbd>⌘</kbd><kbd>K</kbd>. Most people don’t use it. You can also check the “Show Task Viewer Automatically” option to have it appear when Quicksilver is performing tasks such as refreshing the catalog. There’s an image of it in the Catalog section below.

If you enable “Disable Keyboard Triggers when Quicksilver is focused” then keyboard triggers will not work while Quicksilver is activated (i.e., the command window is open). I have no idea why you would want to enable this.

## Interfaces

Interface plugins change the look of Quicksilver’s command window. Install them just like other plugins from the Plugins Preferences. Then select one of the installed interfaces in the Appearance Preference pane using the Command Interface popup. If you use a program like VNC to connect to different machines, you might want to configure them with different interfaces or change the colors on the interface to distinguish them.

The following screenshots show each of the six interfaces at full size so for comparison purposes. These are all the official interfaces available from the Plugins Preferences. 

- **Primer** - The default interface is large and provides more info to help you learn 
- **Window** - Like Primer but smaller and with less info
- **Mini** - Like Primer and Window but even smaller
- **Bezel** - Grey, horizontal panes. Very popular (used in this manual at reduced size)
- **Flashlight** - Looks like Spotlight and appears in top left corner of the screen
- **Menu** -- Fills the OS X menu bar with input panes, doesn’t support the comma trick (TODO make this a link to comma trick).
- **Cube** - A single square pane that rotates as you tab between the panes. Shown above are the first and third sides of the cube on this one command. Note that the order of the command parts (object, action, argument) changes on each side. It’s very slick seeing it rotate.

## Plugins

Quicksilver is designed with a central core that implements some basic functionality but most of the features are implemented in plugins. You can pick and choose which plugin functionality you want, but must install the plugins before that functionality is available. Managing the plugins including finding, installing, enabling, and removing is done entirely from within Quicksilver in the Plugins Preferences (though additional configuration in Preferences or the Catalog may be useful or necessary). You can bring it up from the menu or by activating Quicksilver and typing <kbd>⌘</kbd><kbd>”</kbd>.

The plugins are shown in the right pane, with a checkbox showing if they are enabled, a column showing the version number (which follow no consistent pattern) and the date the plugin was last updated. The left panel shows sets of plugins:

- **Recommended** - recommended for you based on a scan of what applications are installed in the machine.
- **Installed Plugins** - those plugins that are installed in ~/Library/Application Support/Quicksilver/PlugIns/. Only those that are checked are enabled, those not checked are installed, but disabled.
- **All Plugins** - all available plugins from the quicksilver.blacktree.com server. Checked plugins are installed and enabled, unchecked plugins are not installed. <kbd>⌥</kbd>-click on this to show some hidden built-in plugins like Core Support and E-mail Support.
- **Categories** - shows plugins collected into relevant categories by feature. Plugins can be in more than one category. Otherwise behaves like All Plugins, checked plugins are installed and enabled, unchecked plugins are not installed.

Checking a plugin will enable it, downloading and installing it if necessary. Selecting a plugin and clicking the ⓘ button will open a drawer with (usually limited) information about what the plugin does. Selecting one or more plugins and clicking the + button opens a pop-up menu of things you can do to plugins including install, download, copy, and delete. Delete is the only one you’ll typically use from this menu. The last three items in the menu are options you can enable or not. The ↻ button will refresh the list of plugins from [qsapp.com](https://qsapp.com/plugins.php). 

To disable a plugin, uncheck it. Its features will no longer be available but its code will still be loaded into memory. To clean up this memory (possibly fixing stability issues), restart Quicksilver. The plugin is still installed on disk (so it will appear unchecked in the Installed Plugins view) until it is deleted. So, to uninstall a plugin, select it from the list and choose the Delete Selected Plugins option from the menu.

If you expect to see a plugin in the list and don’t, try refreshing the list of plugins.  

If you’re having problems installing plugins check the ownership and permissions on `~/Library/Application Support/Quicksilver/PlugIns/` and its parent directory. Use the Finder’s Get Info command (from the File menu) to see the Ownership & Permissions of a folder. It should be owned by you and you should have permission to read and write it. Usually quitting Quicksilver and removing (or moving) the PlugIns folder or its parent Quicksilver folder and restarting Quicksilver (allowing it to recreate the folder) will solve any problems. Of course removing the Quicksilver folder will remove any customizations you’ve made.

Some people have reported that using the Little Snitch network monitor interferes with Quicksilver’s ability to download plugins. If your plugin list is empty and you run Little Snitch, try disabling it.

## Catalog

The Catalog is the collection of items indexed by Quicksilver during its periodic scans. You  populate it by configuring catalog sources which Quicksilver periodically indexes. This is done in the Catalog panel. You can bring it up from the menu or by activating Quicksilver and typing <kbd>⌘</kbd><kbd>;</kbd>.

Catalog sources are configured into sets shown in the left panel. Most are pre-configured by various plugins and many plugins add sources to the Modules set. The checkbox enables or disables the source. Enabled sources that have been indexed show the number of items found. Note that not all sources are enabled by default after plugins are installed.

At the bottom of the window you can configure how frequently Quicksilver rescans the catalog sources to find (and remove) items. The default is 10 minutes. The ↻ button will manually rescan a selected catalog source. You can manually rescan the whole catalog with the Rescan Catalog command in the Quicksilver menu (only if you have the Dock icon visible) or more conveniently by typing <kbd>⌘</kbd><kbd>R</kbd> after activating Quicksilver. Some interfaces (e.g., Bezel) will show a progress icon while rescanning the catalog. You can also configure the Task Viewer to show automatically during a catalog rescan. Show the Task Viewer by selecting it from the Window menu (if the Quicksilver Dock icon is enabled) or by typing <kbd>⌘</kbd>K after activating Quicksilver. The gear menu in the top right (which is there even if it’s not visible in some interfaces) will let you configure two options: Show Automatically and Resize Automatically. The Task Viewer isn’t all that useful as things usually just work. It could be used to notice when Quicksilver is doing rescans or perhaps to help troubleshoot a slow catalog source (if you’ve configured a file scan to be too deep).

With a source selected click on the ⓘ button to show a drawer with three tabs. Shown below are the tabs for the Desktop source selected in the above image.:

- Source Options - varies based on the kind of source. A file source (shown) allows you to configure depth of scan and file types to be included, see below for details. This is shown greyed out since the Desktop source is not configurable.
- Contents - the list of all items found by indexing this source. You can remove a specific item by unchecking it
- Attributes - provides some info about the source and allows you to enable it and change the name. Include in Global Catalog is whether the source is enabled or not and is the same as the checkbox in the main Catalog panel. Predefined sources have a Create Copy button that will duplicate the source in the Custom catalog set, allowing you to change the source options. 

To find out what catalog source an object comes from, bring up the object in the first pane and use the **Show Source in Catalog** action; the Catalog window will open with the source of the object selected. If the catalog contains unwanted items, this is a way to track down what sources you want to modify or remove. 

Using the + and - buttons in the Custom set you can add and remove additional catalog sources. You can also create custom sources via the Create Copy button in the Attributes tab of pre-defined sources. The + button will show a drop down menu of various source types (aka scanners) which varies based on the plugins installed. Shown at the right are all available scanners. Note that some plugins install catalog sources in the Modules set and others install new scanner types. When trying to determine what a new plugin does, remember to check both places (or read this manual).

The File & Folder Scanner lets you add folders to scan into the catalog. You can also just drag folders into the main catalog pane to add a source. A common thing to want to do is to scan the `~/Documents/` folder deeper than the depth of 2 the default source uses (in the User set). To do this, select the Users set and the Documents source, open the drawer and select the Attributes tab. Click on Create Copy to create a new source in Custom named Documents. The difference is that the Source Options tab of it is editable. Change the depth slider to what you want, I have mine at 3. Many people just select infinity but that’s probably not what you want. Your indexes will take longer and your catalog will be huge which will slow Quicksilver down. Also if you have many extra items in your catalog your searches are more likely to have extraneous results. Remember that you can always navigate to any file in Quicksilver (see the [[Files and Folders]] section) so all you need in your catalog are your more commonly used files. Also you probably don’t want to just index your entire home directory. `~/Library` has many preference and cache files that you don’t want indexed and the Music and Pictures folders are better served by the iTunes and iPhoto plugins and their catalog sources. The File & Folder Scanner can also scan the contents of files to add to the catalog. The scanner can recognize either HTML links or text lines depending on the setting of the Include Contents popup.

The Applications set has 4 sources defined. The Applications (User) source indexes `~/Applications/` to a depth of 3 but also only finds the applications, not the intervening folders. I want those in the catalog so that I can easily move an application into them (e.g., `~/Applications/Games/` and `~/Application/Browsers/`). The Types field in the Source Options tab is what’s useful for this. If you type file extensions (e.g., `.txt`, `.c`, `.doc`, etc.) into it you can filter the kinds of files indexed. You can also enter Mac Type Codes surrounded by single quotes and type tab to have it interpreted. So, to get applications entered as it is in the pre-configured source, enter <kbd>'APPL'</kbd> (including the single quotes). In this example I want folders, so I enter <kbd>‘fold’</kbd> and type tab and it’s replaced with “folder”. I choose a depth of 1 to include my Games and Browsers folders but not folders that some applications come with (or the Contents folders inside the .app packages) . TODO: Some Type Codes are listed here.

Note that the Find All Applications source under the Applications set will search the whole system for application packages. It also indexes any external drives connected. Some people complain that when connecting drives to their machine the drives spin up. To prevent Quicksilver from causing this, uncheck the Find All Applications catalog source.

The QSSpotlightObjectSource allows you to specify a Spotlight query to find items to add to the catalog. See Apple’s documentation for Spotlight’s Query Expression Syntax (TODO) and Common Metadata Attribute Keys (TODO). Unfortunately in B51 this is buggy. It’s difficult to get one of these sources to scan and it sometimes goes into a loop continuously rescanning and using lots of CPU.

The Defaults Reader allows you to index some keys from preferences files (.plist), though it’s a little flakey (doesn’t deal well with paths), is difficult to configure (you must manually specify each key) and doesn’t let you change the plist file, so it doesn’t seem useful.

The Group type is just a a folder for custom catalog sources to be able to group many custom sources in the catalog preferences to make them easier to read. 

QSBackpackPluginSource, Stikkits, Web Search List, and Social Bookmarks are described in other places in this manual. 

In the Quicksilver set there is a source called Quicksilver Catalog Entries. If enabled, an item is added to the catalog for each source configured. These items have names that end with “(Catalog)”. You can select one of these items in the first pane and then type <kbd>→</kbd> to navigate through just that source. If you want to do this often, create a trigger. E.g., the trigger Applications (Catalog) (**Show Contents**) lets you search through just the applications in your catalog (well those that are found via this catalog source). While you can often do this just by typing <kbd>→</kbd> into an object, if you have custom sources configured (say for files of a particular project) this can be very handy.

Above is a screenshot showing all the catalog sources installed under Modules with all plugins installed in B51.

## Actions

TODO

## Handlers

Quicksilver not only makes it easier to work with a variety of applications, it sometimes uses other applications to perform commands. These are configurable in the Handlers Preferences pane.  The list of handlers varies based on which plugins are installed. Shown here are all the handlers available as of B51.

- **Email** - Mail program to use for Email actions (Mail, Gmail, Entourage, or Mailsmith).
- **Instant Messaging** - IM program to use for IM and chat actions (iChat or Adium).
- **Command Line Interface** - Terminal program to use (either Terminal or iTerm) for Terminal actions .
- **String Ranker** - The TextMate Ranker plugin installs a different matching algorithm that can be selected here. See the TextMate Ranker section for details. As of B51 it’s known to cause problems selecting things in the 3rd pane.
- **File System Browser** - The Path Finder plugin installs a handler that can be selected here to have Quicksilver use Path Finder instead of Finder for some file system actions like Reveal.
- **Missing Object Selector** - This is installed by the Constellation plugin. It should be set to Quicksilver and not Constellation Menus.
- **Notification** - Display notifications with Quicksilver, Console or Growl. See the next section.

## Notifications

Quicksilver supports 3 different notification events:

- iTunes Track Changes
- Calculator Results
- Plugin Installation

These are typically displayed using Quicksilver’s built-in notification system which pops up a small window (shown at left for an iTunes track). In Handlers preferences under Notifications you can change to have notifications sent to the Console. If you install the Growl Notifier plugin you can instead choose to have [Growl](http://growl.info/) handle notifications. One limitation is that iTunes notifications generated by Quicksilver and displayed via Growl will not show the track’s rating. Ratings are shown when using Quicksilver’s built-in notifications. 

The Notifications Hub plugin allows finer granularity in configuring notifications. It adds a new preference pane called Notification Hub. There you can configure a default notifier as well as configure specific notifiers for specific events. E.g., iTunes notifications go to the Quicksilver built-in notification notifier while Plugin Installation notifications go to Growl. You can even send the same notification to multiple handlers by adding multiple lines for the same Notification and with different Notifiers. As of B54, The plugin is Intel-only and will not work on a PowerPC Mac.
