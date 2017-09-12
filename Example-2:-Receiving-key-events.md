If a key on the ESD is pressed a KeyEvent is generated. By default those events will not be forwarded. 

There are two ways to receive those events:

1. Add a StreamKeyListener to the StreamDeck
2. Add a StreamItem to the StreamDeck

This example will cover option number 1.

Includes:
```java
import de.rcblum.stream.deck.event.KeyEvent;
import de.rcblum.stream.deck.event.KeyEvent.Type;
import de.rcblum.stream.deck.event.StreamKeyListener;
import de.rcblum.stream.deck.StreamDeck;
import de.rcblum.stream.deck.StreamDeckDevices;
```

Create the StreamKeyListener:
```java
public class ExampleListener implements StreamKeyListener {
	public void onKeyEvent(KeyEvent event) {
		switch(event.getType()) {
		case OFF_DISPLAY :
			System.out.println(event.getKeyId() + ": taken off display");
			break;
		case ON_DISPLAY:
			System.out.println(event.getKeyId() + ": put on display");
			break;
		case PRESSED:
			System.out.println(event.getKeyId() + ": pressed");
			break;
		case RELEASED_CLICKED:
			System.out.println(event.getKeyId() + ": released/clicked");
			break;
		}
	}
}
```

Add the Listener to the stream deck:
```java
StreamDeck streamDeck = StreamDeckDevices.getStreamDeck();
streamDeck.reset();
streamDeck.addKeyListener(new ExampleListener());
```

Thats it. Now when you press a key on the ESD something along the following should be displayed:
```
0: pressed
0: released/clicked
5: pressed
5: released/clicked
11: pressed
11: released/clicked
```