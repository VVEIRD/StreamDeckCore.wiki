This example will explain how to set up the ESD and displaying an image on the first key of the stream deck.

Necessary imports:
```java
import de.rcblum.stream.deck.StreamDeck;
import de.rcblum.stream.deck.StreamDeckDevices;
import de.rcblum.stream.deck.util.IconHelper;
import java.io.File;
```

Get the first connected ESD:
```java
StreamDeck streamDeck = StreamDeckDevices.getStreamDeck();
```

Reset the ESD, so we can dispaly our icon on it:
```java
streamDeck.reset();
```

Load the image "resources/icon.png" from disk:
```java
byte[] iconData = IconHelper.loadImage("resources" + File.separator + "icon.png");
```
The image data is already in the necessary format to be delivered to the ESD. The icons will be cached in memory by IconHelper to reduce load times when on icon is used multiple times.

If the image is already available as BufferedImage, the BufferedImage can be converted to the ESD format:
```java
byte[] iconData = ImageHelper.convertImage(bufferedImage);
```

Send the image data to the first key of the ESD:
```java
streamDeck.drawImage(0,  iconData);
```
