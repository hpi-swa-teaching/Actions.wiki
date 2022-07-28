

## How to apply actions

On the class you want to use as the one that should receive the shortcuts (e.g. a morph or a model) define on class side a method and define the _wantsActions_ pragma in it. 

For example:
```
actions

	<wantsActions>

	^{   
		{'Remove' . #removeItem . 'Removes the currently selected item'}.
		{'Add line' . #addSeparator . 'Adds a seperator/line'}.
	}collect: [:each | AAction createActions: each]
```

If your recompile the method later on after changing something the changes will get applied automatically. So if you for example change the description or the symbol block you can observe the changes directly (e.g. by triggering the assigned shortcut). Only if you change the name of an Action there is some change as this will not get interpreted as renaming but deleting the old action and creating a new one.

## How to define shortcuts

After defining the method you can open the Shortcut Browser by executing ```AShortcutBrowser open```. There you should find the class name you defined the method with the pragma in it on the left side and after you select it you see the names you defined in the triples/quintuples. You can now right click on this items and select _Add keyboard shortcut_. After doing so there opens a Dialog where after hovering over you can press a key combination which will get displayed. This is the shortcut that will get assigned after you press ok. 

It is possible to give one action multiple shortcuts. To delete them right click on the item again and you can now select _Remove \<your shortcut combination\>_ to remove the shortcut.

## How to define default shortcut


To define a default shortcut extend the triple of the _actions_ method to a quintuple an add the key combination at the new free spaces. 

## How to define global actions

## How to make shortcuts triggerable

To be able to trigger the shortcuts you have to write ```AActions shortcutFor: self event: evt``` in a method where keyboard events get processed. For example this could be _keyStroke:_ or _filterEvent:for:_

For example:
```
keyPress: key tree: aTreeMorph event: evt

	AActions shortcutFor: self event: evt
```
