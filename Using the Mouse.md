# Using the Mouse

## Drag and Drop

While it does involve switching between keyboard and mouse, the Quicksilver command window can be a convenient drag & drop source or target. E.g., with an Open File dialog up from some application, rather than navigating in that window you can activate Quicksilver, type to select the file you want to open and then drag it from the first pane into the Open File dialog. To make this a little more seamless there is an [AppleScript Action](docs.blacktree.com/quicksilver/applescript_open_and_save_selection) you can download from the Quicksilver site that add an action to send the file to an open or save dialog, so you can avoid the dragging. To move a file from the desktop to a folder, activate Quicksilver and bring up the folder in the first pane; then just drag the file from the desktop to the folder in the first pane.

You can bring up an email address and drag it into the To: or CC: field of a mail message. Mail.app doesn’t recognize nicknames in it’s matching so using Quicksilver for this might be convenient. Note you have to drag an email address for this to work, not a contact. You can also drag a file into a message as an attachment.

If the application you’re dropping into doesn’t accept the item your dragging from Quicksilver you’ll probably get the name of the item dropped in. E.g., if you drag a file into a web form you’ll find the file name with its full path entered into the form. Do the same thing with a contact to make sure you get a difficult name spelled correctly. Drag a postal address from a contact into a document or a field in an online mapping service (note, the newlines might prevent a web field from getting more than the street address). With proxy objects you can drag the Current Web Page URL or the iTunes Track Now Playing.

## Mouse Triggers

With the Mouse Triggers plugin installed triggers can also be assigned to the Mouse. The Settings tab of the drawer for the trigger is different for a mouse trigger. You can assign triggers to a number of mouse clicks, with or without modifier keys. Note that the Anywhere button in the desktop drawing is actually a button. If you want a trigger to work if you <kbd>⌘</kbd>-right-click anywhere in the window you have to click the Anywhere button for it to work. Also as of B51 it seems the Anywhere checkbox at the bottom is always greyed out. 

You can also activate a trigger when the mouse enters or exits an edge or corner of the screen or if you drag something to an edge or corner of the screen. If you have multiple monitors connected to your Mac you can choose if the trigger will work on all displays or on a particular one. I have Current Application (**Hide**) set when I mouse to the lower left corner. It gives me an easy mouse-based way to hide an application.

Dragging triggers work well with the Mouse Trigger Dragged Object proxy object. E.g., configure these when dragging to a corner or edge for your commonly used application or folder:

- Mouse Trigger Dragged Object (**Open With…**) application
- Mouse Trigger Dragged Object (**Move to…**) folder

Here are some more advanced ones that might require additional plugins:

- Mouse Trigger Dragged Object (**Email to…(**Compose**)**)
- Mouse Trigger Dragged Object (**Compress (**Create Archive**)**)
- Mouse Trigger Dragged Object (**Set Desktop Picture**)
- Mouse Trigger Dragged Object (**Add Tags...**) tags
- Mouse Trigger Dragged Object (**Upload to Site...**) Transmit favorite

Note that if you configure a trigger to activate when mousing or dragging to an edge it might interfere with the shelf or clipboard windows if you have them on an edge. In such a case the trigger will win and you’ll need to use some other means like a key stroke to open the shelf or clipboard windows.

One thing might not be obvious, you can configure the same trigger to activate by multiple means. E.g., if you have an Open Safari trigger assigned to the shortcut <kbd>⌃</kbd><kbd>⌘</kbd>S you can also assign it to having the mouse enter the left edge of the screen, and both will work. You do this by clicking the icon of the type of trigger in the <kbd>⌘</kbd> column of the Triggers preference pane. A pop-up menu appears of the other choices and you can select another one and configure it. Now both work. This can be useful to have two ways to invoke a trigger, one when your hands are on the keyboard and another when one hand is on the mouse. I don’t see a way to remove only one method from a trigger. The - button at the bottom of the screen deletes the whole trigger. For a shortcut you can always change it to not be bound to a specific key by clicking the Edit button and then the delete key. For a mouse trigger you can achieve the same effect by choosing Mouse Entered and selecting no edge or corner.

Most useful on mouse triggers are the **Show Menu**, **Show Contents Menu**, and **Show Action Menu** actions. These bring up a context menu for the object. **Show Contents Menu** creates a menu for the items that would appear if you typed <kbd>→</kbd> to go into the object, it’s like **Show Contents** but in menu form. Items have sub-menus showing the actions you can perform on them and any sub-items they have. **Show Action Menu** shows a menu of the actions you can perform on an object. **Show Menu** shows a menu that combines the contents and actions you can perform. Mouse triggers for Shelf (**Show Contents Menu**) or Clipboard History (**Show Contents Menu**) are very useful.

## Abracadabra Mouse Gestures

For this section install the Abracadabra Triggers plugin. This enables a new trigger type known as a Gesture to go along with Keyboard and Mouse triggers. It also installs an Abracadabra preference pane. 

Abracadabra lets you invoke a trigger by drawing a shape with the mouse. E.g., you can configure Quicksilver to activate the Open Safari trigger by drawing an S on the screen. You configure your shape by drawing with the mouse button down in the pane in the Settings tab of the trigger’s drawer. The “Show zooming trigger window” will show a bezel window that enlarges when a gesture trigger is recognized and executed (like the Display: Show Window option of a keyboard trigger).

In the Abracadabra Preference pane you configure how you invoke all gestures. That is what mouse button you hold down and/or what modifier key you hold down while drawing any gesture. If you have a mouse with extra buttons it’s probably most convenient to use one of them for this as you’ll only need one hand to invoke the gesture. You can also choose the colors used to draw the shape on the screen as you draw and after you finish for a recognized gesture and an unrecognized gesture, as well as sounds to play. 

There’s also an option to Enable LaserKey Support which is a virtual keyboard device made by Cellulon. With it you can make gestures with your finger. Wherever I say mouse gestures here, LaserKey gestures is implied if you’re one of the lucky few to have one of these devices.

Simple gestures are best as you’ll have an easier time remembering them and Quicksilver will have an easier time recognizing them. You can create a gesture for any Quicksilver command (that is trigger). E.g., skipping to the next track in iTunes by drawing a line from left to right. Try a gesture for the **Quit** or **Hide** actions using the Current Application proxy object.

Gestures also go well with limiting the scope of a trigger and using the **Menu Bar Items…** action. This way you can make a trigger to invoke Safari’s Back command or Mail’s Reply command. This usually works best for things that don’t need the keyboard, e.g., navigating in Safari. Using a gesture to bring up a Find dialog probably doesn’t make much sense since you’ll need to type the text to find. Expose actions work well with gestures.

An interesting idea is using the Current Application proxy object and the **Menu Bar Items…** action to invoke an action common in all applications, e.g., Undo or Close. The problem is that many applications dynamically update their menus (e.g., “Undo Typing”) or slightly rename these commands (e.g., Close Window and Close Tab) so the trigger won’t work in all applications. Also there’s no way to select a menu command that is generic and not specific to an application, so this isn’t possible.

## Constellation Radial Menus

Most menus on computers look pretty similar. You click on something and a rectangle appears with commands listed vertically. Move the mouse over the command you want and click and you’re done. The one inefficient part is that if you want to choose the last item you have to move the mouse much farther than if you want the first item. Radial menus take a different approach. They pop up a circle around the mouse and divide the circle into pie pieces, one for each command. In this configuration choosing any item is just a different direction to move the mouse, but not any extra distance. Of course Quicksilver can use radial menus, and they look very very pretty.

For this section check “Enable access for assistive devices” in the Universal Access System Preferences. In addition to Constellation you’ll need to install the Mouse Triggers and User Interface Access plugins. Note that the plugin installs a Missing Object Selector Handler (in Preferences, Handlers) that you can configure, but don’t do that, leave it set to Quicksilver (see note below when discussing the Constellation triggers). The Constellation plugin installs two actions, **Show Radial Menu** and **Show Radial Action Menu**. It also installs a preference pane called Constellation listed in General . Up until B51 it installed a new trigger set on the left of the Triggers preference pane with 3 triggers predefined.

Let’s start with the **Show Radial Action Menu** action. Activate Quicksilver and bring up a folder (these examples use the hard disk) and choose the **Show Radial Action Menu** action. You’ll see a menu appear around your mouse pointer with items for the actions you could choose, as if you had brought up the folder in the first pane and looked at the available actions in the second pane. Moving the mouse into one of the pie slices highlights it, click to perform the action.

In the center to the left is an x in a circle, clicking that will close the menu. To the right is a button with 3 horizontal lines, clicking it will bring up a traditional menu of the items shown in the radial menu. If there are more items to display than fit in the pie slices a down-arrow button appears at the bottom of the center circle. Clicking it or anywhere in the bottom half of the center icon will bring them up. On additional menus an up arrow is displayed and clicking it or anywhere in the top half of the icon will go back.

If you use the **Show Radial Menu** action for the same folder you’ll see not the actions you can do to it but rather the contents of the folder appear in the menu. By clicking the items you can navigate into the folders bringing up additional radial menus of the contents of the sub-folders. The little arrows at the center of the pie slices correspond to >’s in a results list, it shows that there are sub-items. If you click on one without an arrow, a menu opens as if you had done **Show Radial Action Menu** on that object. If you control-click (or right-click) on an item with an arrow in it you will pop up an action menu for that item. If you double-click on an item you will perform the default action for that item immediately. So double-clicking on a folder will open a Finder window of that folder. 

The Constellation preference pane allows you to customize the look of the menu. You can set the size of the menu and the number of slices in the pie. The Edge Behavior setting controls how the menu is displayed when the mouse is too close to an edge to show the whole menu. You can crop the menu (Slice Edge), move the mouse (Slide Mouse), or move the whole screen temporarily (Slide Screen). There are also various options for showing the labels (the above image is using “Around Edge”) and whether submenus are shown when hovering.

TODO: The trigger set is not installed in B51, will it come back? Should I remove the following 3 paragraphs?

The Constellation plugin installs a trigger set called, Constellation. There are three pre-configured triggers: Show Radial Menu for iTunes (on <kbd>F6</kbd>), Show Menu Bar Contents (Change Helper) (on <kbd>F7</kbd>) and Email Dragged Items (on mouse drag and drop into the lower-right corner). The first shows choices as if you had typed <kbd>→</kbd> into iTunes (Recent Tracks, Browse Artists, Genres, Albums, etc.). It’s just the iTunes object with the **Show Radial Menu** action. You can click on these to open other radial menus to browse your music library. With album art showing it’s very pretty. Control-clicking brings up an action menu with Play and Party Shuffle actions.

The second pre-configured trigger pops up a menu that shows the current application’s menu items (like File, Edit, etc.). If you like the idea of radial menus you’ll like this. It’s somewhat special in that there seems to be no way to create this yourself. It’s like the **Show Menu Items** action but in a radial menu. Note: this trigger only works if the Missing Object Selection Handler is set to Constellation. The problem is that setting it to Constellation can (as of B51) cause Quicksilver to crash on some occasions (see Bug 1017). In particular I have problems when using Web Search triggers with a blank third pane. My understanding is that this handler was originally a hack and I suspect it will be removed in a future version of Quicksilver.

With the third pre-configured trigger you drag text or a file to the lower right corner and it pops up a radial menu of Contacts to send to. It’s populated the same as the results list in the third pane of a command with the **Email to…(Compose)** action so it’s a list of commonly used contacts. The trigger is the proxy object Mouse Trigger Dragged Object with the action **Email to…(Compose)** but it pops up this radial menu (which with pictures in your Contacts entries is very pretty).

Those are the basics. You can of course use radial menus for lots of things and create your own triggers for commonly used ones (these will be in the Custom trigger set, not the Constellation trigger set). If you create triggers you probably want them bound to the mouse or at least to shortcuts easily typed with your non-mouse hand. What I think works well for radial menus are things that don’t change position (which isn’t so easy to arrange for) so you can learn them and things with clearly differentiated icons so you can recognize them quickly.

Here are some examples of objects to use the **Show Radial Menu** action on. Many of these are proxy objects which you must enable in the catalog under Quicksilver, Proxy Objects.

- Visible Applications - this is a cool mouse-based alternative to the <kbd>⌘</kbd><kbd>tab</kbd> method of switching applications. (shown at right).
- Track Now Playing - Shows a four part menu of the album, artist, genre, and composer of the current track, ready for easy browsing.
- Artist Now Playing - this shows all the albums by this artist you have in iTunes (with album art)
- Clipboard History 
- Shelf
- Finder Sidebar Items 
- Desktop
- Comma trick - create a trigger collecting several things you use frequently via the comma trick and use **Show Radial Menu** to display them. Works well for contacts, bookmarks, playlists, presentation documents, etc.

I haven’t thought of any good uses of **Show Radial Action Menu** as a trigger.

Instead of using the comma trick you can collect useful things in a folder. Here’s a fun idea I got from the Quicksilver forums. Create a folder and call it something like iTunes Controls. Do a Get Info on it and on the iTunes.app. Copy the iTunes icon to the new folder. Now activate Quicksilver and bring up the Play.scpt that controls iTunes and use the **Reveal** action on it. This will open a finder window inside the iTunes Module.qsplugin showing the scripts. Now copy them to the iTunes Controls you created. Remove the ones you don’t want and rename the remaining ones putting number at the beginning of the name to order them as you want. Now bring up the iTunes Control folder and use the **Show Radial Menu** action to bring up the controls as shown. Save this as a trigger to make these controls easily accessible. If you want to be more creative you can add your own icons for the scripts that don’t have them. Jacob Rus has put some icons and extra scripts together you can download [here](hcs.harvard.edu/~jrus/site/itunes-control.zip).

## Command Objects and Droplets

Commands in Quicksilver can be represented as objects in Quicksilver. To create a command object, activate Quicksilver and enter a command as you normally do, but instead of typing return to execute it, instead type <kbd>⌃</kbd><kbd>return</kbd>. You’ll see a new command window appear in which the object is a new command object of the command you entered and a default action which is probably **Run**.

Other actions that work on commands include **Run**, **Run after Delay...**, and **Run at Time...**. The first, **Run**, is obvious and not particularly useful since just executing the command without creating a command object is easier. The other two are useful as alarms when used with actions like **Large Text** or **Display Dialog**. A delay period is entered as a decimal number followed by an h, m or s to indicate hours, minutes or seconds. E.g., 2h, 10m, 90s, or 1.5h. A number without a suffix is interpreted as minutes. You can combine these separated by spaces such as 2m 30s. You can also enter a time format such as minutes:seconds or hours:minutes:seconds. For example 9:35 or 2:11:30. I believe you can also enter decimal numbers with colons like 1.5:10:00 for 100 minutes but that is probably not useful.

Times for **Run at TIme...** are typically entered as a digital clock, hh:mm:ss although it uses OS X's natural language date parser so things like 3pm December 15, 2008 or next Tuesday at dinner are supposed to work.

There’s also an **Add Trigger** action but in B51 all it seems to do it open the Triggers preference pane. It actually does add a keyboard trigger representing the command but it doesn’t show up in the Triggers list until you restart Quicksilver. You can then assign a shortcut to it.

The **Save Command to File…** action takes a command object and saves it in a file. You enter a folder name as the argument and Quicksilver saves a file there with the extension .qscommand. If you open the resulting file (e.g., by double-clicking it), it will run the command. Quicksilver makes running commands simple and triggers make running command even easier. But for commands that you might run a few times but not enough to bother creating a trigger for, the **Save Command to File…** action can be useful. E.g., if your working on creating a document and you want to send several drafts to a group of people (using the comma trick) it’s easy to save this (complicated) command in a file to rerun.

With a saved command on your Desktop you might want to be able to drag a file onto the command and have it run on that file. This can be done, and this type of saved command is known as a Droplet. To create a droplet, use the Droplet Item proxy object in the command and save it using the **Save Command to File…** action. The command file will have a special icon and a .app extension. Unfortunately in B51 these don’t seem to always work and sometimes create running Droplet processes that have to be quit before you can delete the files.
