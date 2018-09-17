__THIS TUTORIAL IS OUTDATED ATM__

This example creates and uses an IconPackage. At the end the text "Notepad" will be set for the StreamItem, this text will be displayed on the ESD.

IconPackage binds the icon to be displayed at default and one animation together into one object. This can be used on StreamItems to set the displayed icon and the animation easily. For convinience the IconHelper provides methods to store such an IconPackage into an archive plus loading an IconPackage from an archive.

```java
import de.rcblum.stream.deck.StreamDeck;
import de.rcblum.stream.deck.StreamDeckController;
import de.rcblum.stream.deck.StreamDeckDevices;
import de.rcblum.stream.deck.items.ExecutableItem;
import de.rcblum.stream.deck.items.FolderItem;
import de.rcblum.stream.deck.items.StreamItem;
import de.rcblum.stream.deck.items.animation.AnimationStack;
import de.rcblum.stream.deck.util.IconHelper;
import de.rcblum.stream.deck.util.IconPackage;

// Create AnimationStack options template 
AnimationStack animationStack = new AnimationStack(
	AnimationStack.REPEAT_LOOPING, 
	AnimationStack.FRAME_RATE_30, 
	AnimationStack.TRIGGER_AUTO, 
	new byte[0][0]
);
// Create an icon package with the default icon to display, and an animation from a gif.
IconHelper.createIconPackage(
	"resources" + File.separator + "icon.zip", 
	"resources" + File.separator + "icon00.gif", 
	"resources" + File.separator + "icon.gif", 
	animationStack
);

// Load said icon package
IconPackage ip = IconHelper.loadIconPackage("resources" + File.separator + "icon.zip");

// create a executable item, calling "notepad" when pressed
ExecutableItem item0 = new ExecutableItem(
	ip.icon, 
	"notepad.exe"
);

// Load icon package into the item
item0.setIconPackage(ip);

// Create folder structure for use with StreamDeckController
StreamItem[] items = new StreamItem[15];
items[7] = item0;
FolderItem root = new FolderItem(null, null, items);

// Load stream deck and initialize
StreamDeck sd = StreamDeckDevices.getStreamDeck();
sd.reset();
StreamDeckController sdc = new StreamDeckController(sd, root);

// Set text for item
item0.setText("Notepad")

// Set text position for item
item0.setTextPosition(StreamItem.TEXT_POS_TOP);
```
