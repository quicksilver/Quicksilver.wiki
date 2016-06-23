# Concepts and Terminology

Quicksilver is a modular application. This manual is organized around the things that Quicksilver can manipulate such as files, text, music, etc. Various Quicksilver concepts and facilities are introduced here so that the explanations in each following section can make use of them. A term introduced and defined is written like **_this_**.

These are the modifier key abbreviations used:
- <kbd>⌘</kbd>	Command
- <kbd>⌥</kbd>	Option
- <kbd>⌃</kbd>	Control
- <kbd>⇧</kbd>	Shift

Combinations are achieved by holding down one or more modifier keys and typing another key such as a letter, number or punctuation character. E.g., <kbd>⌘</kbd><kbd>;</kbd>, <kbd>⌥</kbd><kbd>⌘</kbd><kbd>S</kbd>, etc. The arrow keys are shown as: <kbd>→</kbd>, <kbd>←</kbd>, <kbd>↑</kbd>, and <kbd>↓</kbd>.

The Quicksilver application runs in the background. Typically there is no menu, dock icon, menu bar icon or other indication of Quicksilver on screen until it is **_activated_** with the shortcut <kbd>⌃</kbd><kbd>space</kbd>, though there are preferences to change this. Preferences are available by typing <kbd>⌘</kbd><kbd>,</kbd> when Quicksilver is activated (this is the Mac standard shortcut for opening Preferences).

![Command Window Terms](/quicksilver/Quicksilver/wiki/images/command_window_terms.png)

Quicksilver commands are entered via two or three panes containing respectively an **_object_**, an **_action_** and if a third pane is needed, an **_argument_**. These are the terms used in this manual, but unfortunately other terms are used in some places in Quicksilver and in the forums and other articles. The Primer Interface labels the panes Subject, Action, and Object. Some forum posts use Subject, Verb, and Object; and others use Direct Object, Verb, and Indirect Object. Much of the built-in plugin documentation refers to objects in the first and third panes as "items". This manual uses the terms in the diagram above. 

When typing in one of the panes, Quicksilver determines what items **_match_** and puts the top choice in the pane and additional, lower ranked matching items are shown in the **_results list_**. This happens for each pane so the results list will contain objects, actions, or arguments depending on which pane is selected.  The results list above is showing the possible arguments that match the entered text <kbd>Q</kbd><kbd>u</kbd><kbd>i</kbd>. The term **_item_** is used for something appearing in the results list, regardless of whether they are objects, actions or arguments.

**_Plugins_** are optional modules that are installed which can add objects, actions or other capabilities to Quicksilver. Plugins are managed entirely from within Quicksilver Preferences including finding, installing, updating, enabling, configuring and removing them. 

The **_Catalog_** is the list of objects that can be selected in Quicksilver's first pane. Quicksilver populates the catalog by scanning **_catalog sources_** that are configured in the Catalog Preferences. The scanning is done in the background at regular intervals (every 10 minutes by default) so the catalog is kept up-to-date.

For example, there is a source for Safari which indexes bookmarks and history into the catalog. Each bookmark is an object in Quicksilver. So are files and folders in the home directory,  contacts in Contacts, all the apps in the Applications directory, albums in iPhoto, the playlists in iTunes, and many other things (provided the appropriate plugins are installed). Note that some plugins (such as Remember the Milk) allow Quicksilver to index things stored on web servers and not merely things on the hard drive.

A Preference pane shows all the available actions. All actions work on objects and actions are available based on the **_type_** of object selected. E.g., the **Open URL** action is only available for objects that are URLs. Actions that require an argument typically end in “…” and arguments are expected to be of a certain type. E.g., the **Email to…** actions expect the argument to be an email address or contact. Actions with optional arguments usually end in "[…]"

Some actions have a complementary action that reverse the object and argument ordering. Consider the two commands: 

> file, **Email To… (Compose)**, address

> address, **Email Item… (Compose)**, file

Notice the names of the actions are slightly different (**To** vs **Item**). Many (but not all) action names hint at the type of argument they take. **Email To….** wants an address to follow. **Email Item…** wants some kind of item to send (text or a file). These email actions are similarly named and many people don't notice they are two different actions. In other cases actions are so differently named people might not notice they are related. For example, to perform a web search on a site like Google the commands are: 

> site, Search For…, query

> query, Find With…, site

There are also unfortunately some actions like **Make New…** which have no complement and don’t hint at what their argument type is. Explaining these actions is one of the reasons this manual exists.

**_Interfaces_** are configurable themes that change the appearance of the command window. They are installed as plugins and can be configured from the Appearance Preference pane. There are two built-in interfaces, Primer and Bezel. Primer is meant for new users as it labels a few things explicitly. Bezel is what has been shown so far and is used predominantly in this manual.

Objects, actions and arguments are selected by typing. As each letter is typed the choices are filtered down from all possible choices to only those that match the input (and these are shown in the results list). The matching method is one of the strengths of Quicksilver. Matches can be by the beginning of the phrase (e.g.,  <kbd>D</kbd><kbd>e</kbd><kbd>s</kbd><kbd>k</kbd> for “Desktop”) or by initials (e.g., <kbd>B</kbd><kbd>A</kbd> for “Browse Artists” which is an iTunes object). The more items (objects and actions) are used, the more quickly they will be matched. After typing <kbd>D</kbd><kbd>e</kbd><kbd>s</kbd> a few times Quicksilver will start guessing “Desktop” and if done often enough, it will start matching after just <kbd>D</kbd>. 

Some items have **_Children_**, e.g., folders have files, contacts have phone numbers and addresses, musical artists have albums, etc. When an item has children there is a > on the right side of the item in the results list. View the children (e.g., go into a folder) by typing <kbd>→</kbd> or <kbd>/</kbd>. The object then changes to the top child and the results list shows the other children. Navigate these by using the <kbd>↑</kbd> and <kbd>↓</kbd> arrows or better yet by typing to match against this list. This is an easy way to navigate folder hierarchies, or any other hierarchies.

Quicksilver's matching algorithm makes finding something specific very efficient and Quicksilver's ability to perform many different actions on objects makes it powerful. The command window is efficient but there are even faster ways to perform commands. **_Triggers_** can be configured to start or complete a frequently used command. Typically keyboard triggers are used to run a command when a global shortcut key is pressed, but there are other triggers that run on mouse events such as clicks, drags or moving into a corner of the screen. Triggers can be invoked at anytime, without having to first activate Quicksilver (with <kbd>⌃</kbd><kbd>space</kbd>). There are built-in triggers to control iTunes (pause, play, skip to the next song or rate the current song) but it's easy to configure them to open a particular application or prompt for a query to send to Google.

**_Proxy objects_** work especially well with triggers. These are special objects which represent something on the system such as the currently selected text (which may be sent to a search engine) or the last downloaded file (which may be opened or moved) or the URL of the current page in Safari (which may be pasted into a document). 

**_Collections_** are groups of objects or arguments built up by using [the comma trick](/quicksilver/Quicksilver/wiki/Invoking-Quicksilver#the-comma-trick).
