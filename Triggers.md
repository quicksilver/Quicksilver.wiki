# Triggers

## Trigger Basics

Triggers allow you to execute Quicksilver commands without having to use the command window. Quicksilver supports executing triggers by typing a keyboard shortcut, clicking or dragging the mouse, or (if you have the Abracadabra plugin installed) making a mouse gesture. Triggers are available whenever Quicksilver is running and you do not have to activate Quicksilver (with <kbd>⌃</kbd><kbd>space</kbd>) to use them. Triggers make it easier to control iTunes, launch applications, perform web searches, or do anything else Quicksilver can do. You can create as many as you want but you probably want them only for the operations you do frequently.

Your trigger configuration is stored in `~/Library/Application Support/Quicksilver/Triggers.plist`. This is useful to know if you want to have the same configuration on several machines, just copy the file between the machines while Quicksilver is not running. 

You define triggers in the Triggers Preference pane. You can go to this pane directly by activating Quicksilver and typing <kbd>⌘</kbd><kbd>’</kbd>. You’ll see several sets in the left side of the preference pane. Some triggers are predefined by Quicksilver itself or various plugins, e.g., you’ll find several in iTunes, and two in Quicksilver. Triggers you create will be in the Custom Triggers set. 

Prior to B51 the Constellation plugin installed its own trigger set with three triggers defined, but it no longer does so.. 

Each trigger is shown by its name which is usually a combination of the object and action to be invoked. The checkbox shows if the trigger is active. The <kbd>⌘</kbd> column shows the type of trigger, in this case they are all activated by a shortcut which is shown in the Trigger column (some are not assigned to keys). If you select a trigger and click on the ⓘ button at the bottom a drawer is revealed with various settings for the trigger. The settings tab looks different for each type of trigger (Gesture, Keyboard, or Mouse). Shown here is the one for a shortcut. You set the shortcut by clicking the Edit button and then typing whatever key you want. You can change the name of the trigger in the top text field. There are various other options to tailor the keystroke to behave exactly the way you want. These are described below.

You can change some options by clicking in the main trigger window. If you click on the command name you can get an edit field to change the name of the trigger. If you click in the Trigger column you can set or change the shortcut. If you click on the icon in the <kbd>⌘</kbd> column you can add another means (Gesture, Mouse) to activate the trigger. Though once you create an additional way, there doesn’t seem to be a way to delete it without deleting the entire trigger.

You create a new trigger by clicking the + button at the bottom and selecting a trigger type from the pop-up menu (Gesture, Keyboard, or Mouse, depending on installed plugins). The Group option is just a way to collect triggers in a group or folder. They don’t perform any function other than helping you organize a lot of triggers. You can’t activate all the triggers in a group at once. Create a Group from the + menu and drag triggers into it. 

Regardless of which type you choose, a special command window appears (populated with the last command you performed) to let you define the command for the trigger. Enter the command and click Save. Then open the drawer to the Settings tab to assign a shortcut, mouse click, or gesture to use to activate the trigger. If you’re creating a keyboard trigger, just click in the Trigger column for this new trigger, the drawer will open and you can just type the shortcut as if you had clicked the Edit button.

By default, triggers are available whenever Quicksilver is running, regardless of what application is active. They can also be limited to function only when a certain application is active or when a certain application is not active. You do this by opening the drawer for a trigger and choosing the Scope tab. The default is “Enabled in all applications” but you can also choose from the popup “Enabled in selected applications” or “Disabled in selected applications”. For the latter two you can type the name of the application into the large box and type tab after the name to have it turn into a blue button. You can then enter another application if you choose. Unfortunately as of B51, you cannot drag and drop an application into the pane.

One place I use this is for a BlogThis bookmarklet in Safari. Like any bookmarklet it is javascript, which in this case opens a small browser window with a blog entry form and the current URL filled in. Since Safari treats it as a bookmark I can’t easily assign a shortcut to it. So I have a Quicksilver keyboard trigger which opens that bookmark (it’s in the Catalog with the other Safari bookmarks) and I have the scope set to work only when Safari is active because it’s not useful in any other application. This way if I accidentally type the shortcut, nothing will happen.  You should be able to configure different commands on the same shortcut scoped to different applications but in B51 it doesn’t seem to work.

Note if you have triggers that use certain features, be cautious about deleting the plugins that supply those features. In particular if you have triggers using mouse gestures from Abracadabra (see below) and if you remove the Abracadabra plugin, the trigger panel may display oddly with some blank lines and missing icons. To correct this, reinstall the plugin (Abracadabra in this case), remove the triggers, and uninstall the plugin.

The following sections discuss each type of trigger with many examples. The commands used will come from many different plugins not covered here. If you want more information on them, look in the relevant sections in Part III of this manual. While you have a lot of freedom in defining triggers anyway you want, some commands are better suited to certain trigger types.

Keyboard Triggers are the most commonly used and are described first. Proxy objects make triggers far more powerful and are described next. Mouse triggers are covered next along with Abracadabra gestures. Related to using the mouse are Constellation menus and regular context menus, so they are described net. Finally using and saving command objects, and droplets is described.

## Keyboard Triggers

If you enter a complete command into the trigger, like choosing an application and the Open action, it will be run when you execute the trigger. If you choose just a partial command, like a web-search and the **Search For…** action, when you execute the trigger a command window will appear with as much filled in as your trigger defines. You can’t have gaps (e.g., you can’t leave the first pane blank and use the **Get Info** action). This is discussed more below. Triggers are given a default name based on the command they represent. Here are some examples:

### Safari (Open) 

The most common simple trigger created is to open an application. Shown here is a trigger to open Safari, it’s just the Safari application in the first pane and the **Open** action in the second. The argument is blank. Notice that when the action is **Open** the default name for the trigger is Open followed by the application. Usually the default name is the object followed by the action in parenthesis. **Open** is special, probably because it’s so common. If in the Extras Preferences you have Application reopen behavior set to activates, then using this trigger when Safari is already running will make it the active application. 

You can obviously make similar triggers to open your favorite applications. Some people create other triggers like Safari (**Quit**) or Safari (**Hide Others**) and put them on the same keys but with different modifiers (e.g., <kbd>⌥</kbd> or <kbd>⇧</kbd>). Others just use the standard OS X shortcuts of <kbd>⌘</kbd>Q and <kbd>⌥</kbd><kbd>⌘</kbd><kbd>H</kbd> to run these on the current application.

### Shelf (Show Contents) and Clipboard History (Show Contents)

The Shelf and Clipboard History are enabled with the Shelf Module plugin and the Clipboard Module plugin respectively. Each enables a window that you typically access with the mouse (see Clipboard and Shelf for details). To get keyboard access to these, first enable the objects in the Catalog under Quicksilver and Shelf & Clipboard (check the box and click the rescan button). If you select these objects in the first pane, you can type <kbd>→</kbd> or <kbd>/</kbd> to open a new results list with their contents. The **Show Contents** action is the equivalent of this and since it’s an action, unlike using <kbd>→</kbd>, you can use it in a trigger. So this trigger will open the shelf in a results list, with the first item selected, and let you type to select any item on the shelf (or the Clipboard History if you use that object). You can also use the **Search Contents** action which is very similar but won’t select the first time and won’t show a results list at first. I prefer **Show Contents** because it has more feedback. You can also use this technique to create a trigger to anything you can type <kbd>→</kbd> into, such as Contacts, iTunes, your Documents folder, etc.

### Wikipedia Quicksearch (Search For…)

Some actions take an argument in the third pane and triggers can use these too. The **Search For…** action will search some web site for the text entered as an argument. See the Web Searches section for the details of using this action. A trigger for a commonly used web search, such as Wikipedia, is very useful. If you specified the argument in the trigger it would search for the same text each time it’s run. However, if you leave the third pane blank, then when the trigger is run, Quicksilver will open a command window with the first two panes filled in (in this case with Wikipedia Quicksearch and **Search For…**), and the third pane selected, ready for you to type the query. Quicksilver is also smart enough to realize that the **Search For...** action wants a text argument and puts the third pane in text mode for you. It even fills in the default text from the OSX Shared Find Clipboard (which you can set in many Cocoa applications with <kbd>⇧</kbd><kbd>⌘</kbd><kbd>E</kbd>). Note, if the third pane isn’t empty when you create the trigger and you want it to be, you can type <kbd>⌘</kbd><kbd>X</kbd> to cut out whatever is there.

I have this trigger configured on the shortcut <kbd>⌃</kbd><kbd>⌘</kbd><kbd>W</kbd>. I type <kbd>⌃</kbd><kbd>⌘</kbd><kbd>W</kbd>, the query and return and the browser opens with the search results. If I want to search for some text in a document, I can select the text, copy it with <kbd>⌘</kbd><kbd>C</kbd>, type <kbd>⌃</kbd><kbd>⌘</kbd><kbd>W</kbd> and then paste the text with <kbd>⌘</kbd><kbd>V</kbd> and type return. That’s pretty easy, but in the next section you’ll see how a proxy objects reduce this to one step.

## Proxy Objects

For this section make sure Proxy Objects are enabled in the Catalog under Quicksilver. Proxy objects are a special kind of object that stands for (or proxies) something else that changes. Having an unchanging object represent something that changes allows you to use it when you don’t know what it will be ahead of time. Here are some more example triggers to make that clearer

### Current Web Page (Paste) 

This example lets you paste the URL of the page Safari is displaying into any other application without switching applications and without having to do a copy step. I have it bound to <kbd>⌃</kbd><kbd>⌘</kbd><kbd>F</kbd> and use it all the time to paste an URL into mail messages, chats, documents, iCal events, etc. The magic is because of the Current Web Page proxy object used in the first pane. It acts like a placeholder for the URL Safari will be displaying when I use this command. When the command is run, this proxy object asks Safari what it’s currently displaying and uses that in the command. Proxy objects allow your triggers to be dynamic and are one of the most powerful features of Quicksilver.

Note the Current Web Page proxy object is poorly named. It should be called Current Safari Page because it doesn’t use the default browser but only Safari (it’s defined in the Safari Module plugin so install that if you don’t see it). If you use OmniWeb you can use the OmniWeb Active Page proxy object. Unfortunately as of B51 there are no equivalent proxy objects for other browsers.

### Current Selection (Find With…) Wikipedia Quicksearch

The Current Selection proxy object gets the selection from the frontmost application. It uses a service internally so it only works with Cocoa applications (e.g., Safari, Mail, Preview, iWork, etc.). That’s most modern Mac apps but the notable exceptions are MS Office and Firefox (try Camino instead). Still, it’s remarkably useful.

It should be possible to use this proxy object as the argument in the Wikipedia search trigger above, so that you could select text in some Cocoa application, invoke the trigger, and have the search run. However in B51 I can’t get Current Selection into the third pane (even with pasting). But the **Search For…** action has a complementary action called **Find With…** that takes the query text as the object and the search site as the argument. I have a trigger of the Current Selection proxy object with the  **Find With…** action and the Wikipedia Quicksearch argument bound to the shortcut <kbd>⇧</kbd><kbd>⌃</kbd><kbd>⌘</kbd><kbd>W</kbd>. 

It’s useful to assign triggers to shortcuts in some pattern so they are easier to remember. I use <kbd>⌃</kbd><kbd>⌘</kbd><kbd>W</kbd> to search Wikipedia for text I enter, and I add <kbd>⇧</kbd> to the sequence to search for selected text. I have similar pairs of triggers for other quick searches such as Google (<kbd>⌃</kbd><kbd>⌘</kbd><kbd>G</kbd>), IMdB (<kbd>⌃</kbd><kbd>⌘</kbd><kbd>F</kbd>), and Amazon (<kbd>⌃</kbd><kbd>⌘</kbd><kbd>Z</kbd>). These triggers are some of the most frequent ways I use Quicksilver.

If you’re now convinced that proxy objects are amazing, you probably want to know what other proxy objects are available. Open the Catalog, select the Quicksilver set and then select Proxy Objects source, click the ⓘ button at the bottom to open the drawer and look at the contents tab. Or you can look at the table below which organizes them into similar categories. Note that some third party plugins might install additional proxy objects.

- iTunes
    - Album Now Playing
    - Artist Now Playing
    - Current Playlist
    - Current iTunes Selection
    - Selected Playlist
    - Track Now Playing
- Finder
    - Finder Selection
    - Mounted Disks
    - Network Disks
    - Removeable Disks
- iPhoto
    - Current iPhoto Selection
    - Selected iPhoto Album
- Quicksilver
    - Clipboard Contents
    - Current Selection
    - Current Web Page
    - Last Command
    - Last Object
    - Quicksilver Selection
- Mouse
    - Mouse Trigger
    - Dragged Object
    - Droplet Item
- Applications
    - Current Application
    - Previous Application
    - Hidden Applications
    - Visible Applications

It’s obvious from the name what most of them do, with a few exceptions. The Current Web Page proxy object really should be called Current Safari Page. The Mouse ones are covered below. The Quicksilver Selection proxy object represents what is in the object pane (aka first pane). This allows you to assign shortcuts to particular actions (or actions and arguments). E.g., create the trigger Quicksilver Selection (**Get Info**) and assign it to <kbd>⌃</kbd><kbd>⌘</kbd><kbd>I</kbd>. Now you can activate Quicksilver, select a file object in the catalog or navigate to one in the filesystem and type <kbd>⌃</kbd><kbd>⌘</kbd><kbd>I</kbd> to bring up the Finder’s Info pane of that file. You don’t even have to tab to the action pane. You might think you could scope this trigger to only work in Quicksilver but that’s probably not what you want. If you do so, the trigger will only work if Quicksilver is active and frontmost, with its menu bar displayed. When you activate it with <kbd>⌃</kbd><kbd>space</kbd>, this isn’t usually the case. If you’re in some other application and activate Quicksilver, that other application is still considered active so the trigger isn’t available. Therefore you probably don’t want the Get Info trigger on the Finder’s binding of <kbd>⌘</kbd><kbd>I</kbd> since that with interfere with every application which usually defines that for toggling italics.

Sometimes when creating triggers with proxy objects, the action you want doesn’t appear in the list. As you’ve probably noticed, Quicksilver normally narrows down the action list to only those that are relevant. Sometimes proxy objects confuse it because they represent something else. If this happens you can work around it with copy and paste. It’s not obvious but if you bring up a regular command window (with <kbd>⌃</kbd><kbd>space</kbd>), when you tab to the action pane you can type <kbd>⌘</kbd><kbd>C</kbd> to copy the action. You can then paste it into the second pane of the trigger definition window with <kbd>⌘</kbd><kbd>V</kbd>. You can also cut an item out with <kbd>⌘</kbd><kbd>X</kbd>. This is useful when creating commands that do a web search with the **Search For…** action and you want a blank third pane. There are many other proxy objects giving you access to interesting things to use in triggers such as Track Now Playing (in iTunes), Current Application, Previous Application, Finder Selection, etc. Experiment to see what you find useful.

## More on Triggers

The possibilities for triggers seem endless. Here are some triggers people have posted on the Quicksilver forums as their favorites:

- Documents (**Open**) - the Finder doesn’t have a shortcut for this
- Finder Selection (**Go To Directory in Terminal**)
- Finder Selection (**Rename…**) - Cocoa text editing bindings are available
- Finder Selection (**Scale Image…**) 400 
- Finder Selection (**Open With…**) TextMate
- Current Application (**Menu Bar...**)
- Current Application (**Menu Bar Items...**)
- Current Application (**Show Menu Items**)
- Current Application (**Relaunch**)
- Current Application (**Hide Others**) - though <kbd>⌥</kbd><kbd>⌘</kbd><kbd>H</kbd> already works in most every application
- Previous Application (**Open**) - go back to what you were doing last, toggle between two apps
- Artist Now Playing (**Show Contents**)
- Browse Albums (**Search Contents**)
- killall Dock (**Run Command in Shell**) - or any other frequent shell command
- pbpaste | pbcopy (**Run Command in Shell**) - copies the clipboard without formatting
- date (**Run Command in Shell**) - acts like a clock
- Current Web Page (**Open With…**) Camino - or any other browser
- Removeable Disks (**Eject**) - great to clean up mounted disk images
- Network Disks (**Eject**)

There are some limits to triggers that you can create. You can’t save a trigger with a dynamic action. Dynamic actions are those that ask the application at runtime for their content. So the Current Application (**Menu Bar…**) trigger above works, but you can’t do Current Application (**Menu Bar…**) Help. Also actions that appear only for particular applications can’t be saved as triggers, so you can’t do Mail (**Get New Mail**). For some of these you can physically create the trigger but they won’t save properly and will be broken on Quicksilver relaunch.

The Settings tab in the drawer lets you set various options for a keyboard trigger. “Shortcut” lets you set the key. “Activate” lets you determine if the trigger activates when the key is pressed or released, and lets you set it to repeat if the key is held down for a period of time (useful for a fast-forward script). With a “Delay” set, the trigger won’t activate until the key has been held down for the number of specified seconds. The “Display” “Show Window” option shows a command window when the trigger is activated which is useful to see feedback that a trigger has executed. 

A delay can be useful for some dangerous commands that you don’t want to execute if you accidentally type the key. E.g., if you had a shortcut to Run the Quit All Visible Applications script from the Extra Scripts plugin, you might configure it to only execute if you hold the key down for 2 seconds.

TODO: You can define combinations of triggers to do one operation on immediate press and a second on a press an hold. E.g., you can define <kbd>⌃</kbd><kbd>⌘</kbd><kbd>I</kbd> to open your Inbox and a second <kbd>⌃</kbd><kbd>⌘</kbd><kbd>I</kbd> trigger to Get New Mail if you hold it down for 2 seconds. (one key for mail, holding it checks for new mail and then opens it) You can also configure triggers that use two scripts, one on start, one on finish.

If you create a lot of keyboard triggers it’s probably best to use some system to remember them.  Some people put applications on their function keys, others use mnemonic keys like <kbd>⌃</kbd><kbd>⌘</kbd><kbd>S</kbd> for Safari. In examples above <kbd>⌃</kbd><kbd>⌘</kbd><kbd>W</kbd> did a Wikipedia search and adding a <kbd>⇧</kbd> to the shortcut did the same thing with the current selection. Someone posted on the forums a scheme using <kbd>⌥</kbd><kbd>⌘</kbd><kbd>*letter*</kbd> and <kbd>⌃</kbd><kbd>⌥</kbd><kbd>⌘</kbd><kbd>*letter*</kbd> for Applications, <kbd>⇧</kbd><kbd>⌥</kbd><kbd>⌘</kbd><kbd>*letter*</kbd> for Folders , <kbd>⇧</kbd><kbd>⌃</kbd><kbd>⌘</kbd><kbd>*letter*</kbd> for iChat buddies. The important thing is to find something that works for you. It can be difficult to work around keys used by applications you use (particularly if you use TextMate or Emacs), but it can be done. The next sections describe using triggers with the mouse instead of shortcuts.
