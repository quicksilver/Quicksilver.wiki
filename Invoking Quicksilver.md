# Invoking Quicksilver

## Activating Quicksilver

OS X uses the term activate to mean switching to an application (starting it if necessary).  In fact there's a Quicksilver action called Activate that does just that. The menu bar show the menus of the active application. But Quicksilver runs in the background and unless it's Preferences are open, it's not the active application (it's menu isn't in the menu bar). Activating Quicksilver, that is making it ready to use, is typically done by using the keyboard shortcut (by default <kbd>⌃</kbd><kbd>space</kbd>) to bring up the command window. The first pane is selected and ready to find something in the Catalog via typing.

## Selecting Items

With Quicksilver activated and the first pane selected, type some characters and an object will appear. To bring up a Contacts entry for Abraham Lincoln (doesn't everyone have him in their Address Book?), type <kbd>a</kbd><kbd>b</kbd><kbd>r</kbd><kbd>a</kbd><kbd>h</kbd><kbd>a</kbd><kbd>m</kbd>, <kbd>a</kbd><kbd>b</kbd><kbd>r</kbd><kbd>a</kbd><kbd>h</kbd>, <kbd>a</kbd><kbd>b</kbd>, or maybe just <kbd>a</kbd><kbd>l</kbd> to select it. The trick is to keep typing the name of item until it appears in the first pane (and at the top of the results list).

If it doesn't quite make to the top of the results list, scroll through the list and find the item and click it to select it. This can happen if there are several objects with the same name, for example a Contacts entry for Abraham Lincoln and a Finder folder named the same thing.

Quicksilver remembers what's been typed and what's been selected and learns to guess better as its used. If I type <kbd>a</kbd> and pick Abraham Lincoln's Contacts entry, Quicksilver will start to guess it more often instead of the folder of the same name or "AirPort Utility" or "Adium" or other things that begin with "a".

The matching algorithm that Quicksilver uses for selecting objects (it's not used for selecting actions) and how you can help it learn more efficiently are discussed below. 

Quicksilver includes a lot of things in its Catalog but to keep things fast it doesn't include everything on the system and unlike Spotlight it doesn't index the contents of objects, just their names. Lincoln's Contact entry may have his phone number and email address, but typing them in the first pane won't match the Contact. Quicksilver can navigate an iTunes music collection, but doesn't include all songs and artists in the Catalog. 

That’s not to say Quicksilver can’t use and manipulate these things. Once a parent object (in these example a contact or the iTunes apps) is selected, typing <kbd>→</kbd> will move into the object and the results list will show its children (the contact fields or music collection). The results list displays items with children by showing a > at the far right. Navigating like this is often referred to as "right-arrowing into an object". Similarly <kbd>←</kbd> will select the parent object. Quicksilver can navigate files and folders this way too. So while every file might not be indexed in the Catalog, the entire filesystem can be navigated using the arrow keys in Quicksilver. Since this is so common, the <kbd>/</kbd> key is a synonym for <kbd>→</kbd> and <kbd>⇧</kbd><kbd>/</kbd> (which is <kbd>?</kbd> on American keyboards) can be used for <kbd>←</kbd>.

A mouse or trackpad can be used to navigate the results list, but Quicksilver can do virtually anything from the keyboard. The <kbd>↓</kbd> and <kbd>↑</kbd> keys will move the selection in the results list down and up one item. For touch typists, the keystrokes <kbd>⌃</kbd><kbd>N</kbd> (next) and <kbd>⌃</kbd><kbd>P</kbd> (previous) will do the same thing and <kbd>⌃</kbd><kbd>V</kbd> and <kbd>⌥</kbd><kbd>V</kbd> will scroll the results list down or up one whole screen.

For Vim users, <kbd>⌃</kbd><kbd>H</kbd>, <kbd>⌃</kbd><kbd>J</kbd>, <kbd>⌃</kbd><kbd>K</kbd>, and <kbd>⌃</kbd><kbd>L</kbd> can also be used in place of the arrow keys.

By default Quicksilver shows the results list after a short delay. This behavior can be changed to Immediately or Never in the Command Preferences under “Show other matches”. There is also a choice to configure the spacebar to behave like <kbd>↑</kbd> or <kbd>→</kbd>.

## Dealing with Typos

There are some subtle differences that are harder to explain than to use, but if you make a typo while searching there's no way to delete just a letter or two. The delete key <kbd>⌫</kbd> clears the whole search leaving Quicksilver at the current level and the escape key <kbd>⎋</kbd> will clear the whole search resetting Quicksilver back to the top level of navigation. The keys <kbd>⌃</kbd><kbd>U</kbd> and <kbd>⌘</kbd><kbd>X</kbd> will reset the search entirely, moving back to the top level. If a Quicksilver pane is in text mode these behave slightly differently, as shown below.

| Key | Regular Mode | Text Mode |
| --- | ------------ | --------- |
| <kbd>⌫</kbd> | clears search, leaves object, leaves results list, same level | deletes one character |
| <kbd>⌫</kbd><kbd>⌫</kbd> | same as <kbd>⌫</kbd> | deletes two characters |
| <kbd>⎋</kbd> | stops search, leaves object, closes results list, back to top | leaves text mode |
| <kbd>⎋</kbd><kbd>⎋</kbd>  | closes window, back to top | closes window |
| <kbd>⌃</kbd><kbd>U</kbd> | empty’s window, dismisses results list, back to top | nothing |
| <kbd>⌘</kbd><kbd>X</kbd> | empty’s window, dismisses results list, back to top | deletes selection |

The Command Preferences has an option, “Reset search after” time. This is how long between keystrokes Quicksilver waits before reseting the search. So if it’s set to .85 seconds and it’s been 1 second since a key has been typed, typing another one will start the search in the same level of navigation.

## TODO: Combining Activation and Selection

There are faster ways to use Quicksilver too. You can activate it and put something in one or more panes at the same time. Triggers let you define key sequences, mouse clicks, and mouse gestures that will activate Quicksilver and fill in some panes and even execute commands immediately. These are discussed in more detail below but it’s worth describing two triggers now. 

In the Triggers Preferences under Quicksilver are two predefined triggers: **Command Window with Selection** and **Command Window in Text Mode**. The first opens a command window with the current application’s selection in the first pane. This is typically text, though for the Finder this is one or more selected files or folders. Some other applications like iPhoto and iTunes also allow their non-text selection to be brought into Quicksilver. The second trigger will bring the selection into the first pane but will put that pane into text-mode so you can edit it.

Quicksilver installs two services available in other applications (look in the application’s menu under Services and you’ll see Quicksilver). The two services are **Get Current Selection (Internal)** and **Send to Quicksilver**. The fact that there are two of them is a quirk of the implementation, you can use either, but **Send to Quicksilver** is the one meant to be used from the menu. It activates Quicksilver and puts the application’s current selection (typically text) into the first pane. The other service is the internal mechanism that enables <kbd>⌘</kbd><kbd>⎋</kbd>  and the Current Selection proxy object (used in triggers). These basically accomplish the same thing as **Send to Quicksilver**. Apple’s Front Row also uses <kbd>⌘</kbd><kbd>⎋</kbd> by default and this conflicts with the Quicksilver service. You can change the Quicksilver key binding in Quicksilver’s Preferences, under Command, using the Alternate Services Menu Key setting. Or if you prefer, the Front Row shortcut can be changed in the Keyboard & Mouse system preferences in the Keyboard Shortcuts tab. Even if you uncheck it, Front Row still works with the Apple Remote. I have the **Command Window with Selection** trigger mentioned above assigned to <kbd>⌘</kbd><kbd>⎋</kbd>. TODO: If <kbd>⌘</kbd><kbd>⎋</kbd> isn’t working for you, check in the Catalog under Quicksilver that Internal Commands is enabled.

Yet another way to put the selection into the object pane is to activate Quicksilver and then type <kbd>⌘</kbd><kbd>G</kbd>. This is slower than the other methods since you have to activate Quicksilver first, but since I learned it first, it’s in my fingers, so I use it a lot. By default <kbd>⌘</kbd><kbd>G</kbd> only puts the Finder’s selection into the first pane. TODO: in the Extras Preferences checking “Pull selection from front application instead of Finder” will make <kbd>⌘</kbd><kbd>G</kbd> behave just like <kbd>⌘</kbd><kbd>⎋</kbd>, using the same mechanism.

If Quicksilver is already running, clicking on the Quicksilver.app icon will bring up the command window. If you drag and drop something onto the icon it will be selected in the first pane. This is convenient if Quicksilver is in your Dock, but people also put it in the Finder’s sidebar or toolbar. This is particularly useful if you hide your Dock and use Finder windows often (I find the more I use Quicksilver, the less I use the Finder).

There are other, less obvious ways to select something in a Quicksilver command window pane. As discussed above you can type <kbd>⌘</kbd><kbd>G</kbd> to choose the Finder’s selection (or possibly the selection of the frontmost application). You can also paste something into the pane with the standard key binding <kbd>⌘</kbd><kbd>V</kbd> and you can drag and drop something into a pane as well (you need to start the drag before invoking Quicksilver). 

You can select the last object used by typing <kbd>⌘</kbd><kbd>[</kbd> after activating Quicksilver. In fact it recalls the entire last command, that is the object, action and argument used. Unfortunately as of B51 it toggles between the last command and the current one and you can’t select earlier ones by typing <kbd>⌘</kbd><kbd>[</kbd> again.

## TODO: Immediate Execution

You can create triggers that perform an entire command, like open an application or anything else. Triggers are great but they require you to pre-configure them. You can also perform a command by holding down the key you use to select a subject or action. For example, if you type ad to select Adium.app and hold down the <kbd>D</kbd> then Quicksilver will execute the default action which should be **Open**. As described above, for me typing a will default to the Contacts contact for my friend Ashish.  I can activate Quicksilver and hold down <kbd>A</kbd> to open an email message (the default action for a contact) addressed to her. 

This trick also works for actions.  If you hold down the last key you type to select an action it will execute it. So I can select Ashish in the first pane, tab to the second and hold down <kbd>E</kbd> to use the **Edit Contact** action. This method is a little risky if you don’t know what the action will be, but if you do it’s a little faster and there’s no trigger configuration needed. It’s less risky when you realize you can configure the ranking of actions in the Actions preference pane.

To make it faster you can type the letter with the <kbd>⇧</kbd><kbd>⌘</kbd> modifiers from the first pane. So to edit Ashish’s contact entry I would activate Quicksilver, type a to bring up her entry and then type <kbd>⇧</kbd><kbd>⌘</kbd><kbd>E</kbd> to have Quicksilver execute the command. This only allows you to use one letter to identify the action and has the same risk that you have to know what action will be run, but if you do, it can be convenient.

TODO: holding down <kbd>tab</kbd> in first pane will execute the command. Holding down <kbd>→</kbd> or <kbd>/</kbd> when navigating will too.

## The Comma Trick

A non-obvious feature is known as the **_comma trick_**. The <kbd>,</kbd> key allows multiple items to be selected in first or third pane and then a single action can operate on all of them with one command. This can move several files to the same place or address an email to multiple people.

Activate Quicksilver, select an item, type <kbd>,</kbd> and then select another item. A collection of smaller icons accumulate at the bottom or left of the object pane depending on the interface used (the menu interface does not support the comma trick). Any number of items can be selected, after which <kbd>tab</kbd> to the action pane and continue as normal.

Another way to select multiple items is with <kbd>⌘</kbd><kbd>A</kbd>. It will select all the items in the results list as if the comma trick had been used individually for all of them. If the results list is long this can take a long time. It’s most useful to operate on all the items in a small folder (e.g., deleting, moving, or tagging them all).

Collections can be browsed using <kbd>⌃</kbd><kbd>[</kbd> and <kbd>⌃</kbd><kbd>]</kbd>. The currently selected object can be removed from the collection with the <kbd>⌫</kbd> key.

## Filtering the Results List

The default behavior of Quicksilver is to **_filter_** the results list when searching. As keys are entered, things that don't match are removed from the results and the remaining items are sorted based on who well they match what was entered.

There's an often overlooked gear menu at the top right of the results list. It can change the search mode of the results list. Instead of filtering the results list can be set to snap to a match. The items remain sorted and as keys are typed the selected item is changed (and the list scrolled) but non-matching items aren't removed from the list. 

Sometimes these behaviors are known as **_narrowing_** (filtering) and **_selection_** (snapping).

TODO: (is this right?)

- **_Filter Results_** - Filters the current results list.
- **_Filter Catalog_** - Filters, but also includes the entire contents of the top-level catalog. Lasts until you type esc or activate Quicksilver again (<kbd>⌃</kbd><kbd>space</kbd>).
- **_Snap to Best_** - scrolls the results list to the best match but doesn’t remove non-matching items.

## TODO: Helping the Matching Algorithm

Quicksilver learns what you do (and makes that easier to do) because of its matching algorithm. It remembers what commands you execute and what you did to call them up, do them a few times and they get easier to call up. However if you do things that are similarly named it confuses Quicksilver and it won’t guess as quickly as it could. Fortunately you can teach it. Triggers, described above, are the fastest way to do things in Quicksilver, but there are only so many keystrokes you can remember. Here are some other techniques you can use.

If you activate Quicksilver and start typing into the object pane you’ll see a results list appear of items that match what you’ve typed. The order of the items is known as their **_rank_**. The first item is ranked 1 the second is ranked 2, etc. For objects, the rank is determined based on the score of the items. **_Score_** is computed based on how well an item matches what you typed. 

Theoretically, items move to second place rank the first time they are used to match some input. The second time they are used they get ranked first. The circle to the left of the item indicates how well the item matches the typed input. The darker the circle, the stronger the match (i.e., the higher the score).

You can manually adjust the score of an item by <kbd>⌃</kbd>-clicking on it to bring up a menu of choices.  If you choose “Set as Default for…” then the selected item will match if you type the same input again. You can undo an abbreviation by choosing Decrease Score in the menu.

Setting a default works for what you’ve typed, but say you want to set as a default something that is mid-way in a very long list that you don’t want to scroll through. As an example say you want z to bring up your Amazon bookmark and that if you type <kbd>z</kbd>, Amazon is further down the list than you want to look. In that case, use the **Assign Abbreviation** action. Bring up the object you want in the first pane (www.amazon.com), choose **Assign Abbreviation** as the action, and in the third pane enter the abbreviation you want via text mode (<kbd>z</kbd>). Now if you type that abbreviation in either the first or third pane, your choice will be ranked first. This happens because exactly matching an abbreviation causes the item to have a very high score. Note abbreviations will only work if they match the input string in some way. 

You can’t set <kbd>irc</kbd> to be an abbreviation for Colloquy.app because if you typed <kbd>irc</kbd>, Colloquy would not appear in the results list. Say you don’t use Activity Monitor often and when you want it you can never remember its name but you think of the word “processes”. Quicksilver doesn’t help here since it doesn’t relate “processes” to Activity Monitor, and as a result Abbreviations don’t work for this. TODO: (this doesn’t work) But you can use Finder aliases. Find the Activity Monitor.app in `/Applications/Utilities/` and create an alias for it called Processes.app. Put the alias someplace that Quicksilver will index it. Now if you type processes quicksilver will suggest your new alias.

The above is all for objects in the first and third panes. Actions in the second pane work a little differently. Actions have no score, their rank is statically determined by their order in the Actions Preferences. You can manually change the order by dragging and dropping them (for this to work you must sort by the Rank column).

## TODO: synonyms

## TextMate Ranker

A slightly different matching algorithm can be installed using the TextStart Ranker plugin and selecting it as the String Ranker handler in Preferences. In general it works better matching acronyms over continuous letters in the name of something. Specifically, it makes two changes to the algorithm. 

The first is that it favors letters at the beginning of words more. E.g., if the input is <kbd>A</kbd><kbd>M</kbd> it will match "Activity Monitor" over "Amazon" since two beginning of word letters are matched instead of just one. The second difference is that it favors input that matches a higher percentage of the words. So the input <kbd>A</kbd><kbd>M</kbd> will favor "Activity Monitor" over "Audio MIDI Setup" since all the words are matched (2 out of 2) instead of two thirds of them (2 out of 3).

TODO: (is this still the case?) However there are reported problems with matching things in the third pane such as when using the **Open With…** action or the **Email to…** action. Sometimes no results match in the third pane.
