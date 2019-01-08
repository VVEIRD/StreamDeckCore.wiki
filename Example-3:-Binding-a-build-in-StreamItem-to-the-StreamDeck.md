If a key on the ESD is pressed a KeyEvent is generated. By default those events will not be forwarded. 

See ```tutorial.de.rcblum.stream.deck.Example3_Binding_a_build_in_StreamItem_to_the_StreamDeck.java``` for the corresponding code.

There are two ways to receive those events:

1. Add a StreamKeyListener to the StreamDeck
2. Add a StreamItem to the StreamDeck

This example will cover option number 2.

There are folowing build-in StreamItems as of now:
1. `ExecutableItem`, an item that will execute an external program as soon as the bound key is released
2. `RunnableItem`, an item that will execute an Runnable task as soon as the bound key is released
3. `FolderItem`, an Item that can contain up to 14 StreamItems, to be used with StreamDeckController
4. `PagedFolderItem`, an Item that can contain any amount of StreamItems, to be used with StreamDeckController
5. `ProxyItem`, an Item to wrap another item in it and have a different icon for it.
6. `ToggleItem`, an item that can be toggled on and off, if a switch is needed

***

Includes:
```java
import de.rcblum.stream.deck.device.IStreamDeck;
import de.rcblum.stream.deck.device.StreamDeckDevices;
import de.rcblum.stream.deck.items.ExecutableItem;
import de.rcblum.stream.deck.items.RunnableItem;
import de.rcblum.stream.deck.util.IconHelper;
import de.rcblum.stream.deck.util.SDImage;

import java.io.File;
```

Create the ExecutableItem with the icon "icon1.png":
```java
SDImage img1 = IconHelper.loadImage("resources" + File.separator + "icon1.png");
ExecutableItem executableItem = new ExecutableItem(img1,"explorer.exe");
```

Create the RunnableItem with the icon "icon2.png":
```java
SDImage img2 = IconHelper.loadImage("resources" + File.separator + "icon2.png");
RunnableItem runnableItem = new RunnableItem(img2,
	new Runnable() {
		public void run() {
			System.out.println("Runnable task has been called.");
		}
	}
);
```

Now bind the two items to the 6th and 10th key on the StreamDeck:
```java
// Get the first connected (or software) ESD:
IStreamDeck streamDeck = StreamDeckDevices.getStreamDeck();
// Reset the ESD so we can display our icon on it:
streamDeck.reset();
// Set the brightness to 75%
streamDeck.setBrightness(75);
// Add the executable item to the 6th key (First key from the right of the second row)
streamDeck.addKey(5, executableItem);
// Add the runnable item to the 10th key (Last key from the right of the second row)
streamDeck.addKey(9, runnableItem);
```