If a key on the ESD is pressed a KeyEvent is generated. By default those events will not be forwarded. 

There are two ways to receive those events:

1. Add a StreamKeyListener to the StreamDeck
2. Add a StreamItem to the StreamDeck

This example will cover option number 2.

There are two build-in StreamItems as of now: 
1. ExecutableItem, an item that will execute an external program as soon as the bound key is released
1. RunnableItem, an item that will execute an Runnable task as soon as the bound key is released

***

Includes:
```java
import de.rcblum.stream.deck.event.KeyEvent;
import de.rcblum.stream.deck.event.KeyEvent.Type;
import de.rcblum.stream.deck.event.StreamKeyListener;
import de.rcblum.stream.deck.StreamDeck;
import de.rcblum.stream.deck.StreamDeckDevices;
import de.rcblum.stream.deck.items.ExecutableItem;
import de.rcblum.stream.deck.items.RunnableItem;
```

Create the ExecutableItem with the icon "icon1.png":
```java
byte[] img1 = IconHelper.loadImage("resources" + File.separator + "icon1.png");
ExecutableItem executableItem = new ExecutableItem(img1,"explorer.exe");
```

Create the RunnableItem with the icon "icon2.png":
```java
byte[] img2 = IconHelper.loadImage("resources" + File.separator + "icon2.png");
RunnableItem runnableItem = new RunnableItem (img2,
	new Runnable() {
		public void run() {
			System.out.println("Runnable task has been called.");
		}
	}
);
```

Now bind the two items to the 6th and 10th key on the StreamDeck:
```java
StreamDeck streamDeck = StreamDeckDevices.getStreamDeck();
streamDeck.reset();
// Add the executable item to the 6th key (First key from the right of the second row)
deck.addKey(5, executableItem);
// Add the runnable item to the106th key (Last key from the right of the second row)
deck.addKey(9, runnableItem);
```