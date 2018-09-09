This example will explain how to set up the ESD and displaying an image on the first key of the stream deck.

See ```tutorial.de.rcblum.stream.deck.Example1_Displaying_A_Key.java``` for the corresponding code.

Necessary imports:
```java
import de.rcblum.stream.deck.device.IStreamDeck;
import de.rcblum.stream.deck.device.StreamDeckDevices;
import de.rcblum.stream.deck.util.IconHelper;
import de.rcblum.stream.deck.util.SDImage;
```

Get the first connected (or software) ESD:
```java
IStreamDeck streamDeck = StreamDeckDevices.getStreamDeck();
```

Reset the ESD, so we can dispaly our icon on it:
```java
streamDeck.reset();
```

Set the brightness to 75%:
```java
streamDeck.setBrightness(75);
```

Load the image "resources/icon.png" from disk:
```java
SDImage iconData = IconHelper.loadImage("resources" + File.separator + "icon.png");
```
The image data is already in the necessary format to be delivered to the ESD. The icons will be cached in memory by IconHelper to reduce load times when on icon is used multiple times.

If the image is already available as BufferedImage, the BufferedImage can be converted to the ESD format:
```java
SDImage iconData = IconHelper.convertImage(bufferedImage);
```

Send the image data to the first key of the ESD:
```java
streamDeck.drawImage(0,  iconData);
```

Wait 10 seconds:
```java
Thread.sleep(10_000);
```

Reset the stream deck to display nothing:
```java
streamDeck.reset();
```

Set the brightness to 0%:
```java
streamDeck.setBrightness(0);
```

Tell the device to shutdown:
```java
streamDeck.stop();
```

wait for the device to shutdown:
```java
streamDeck.waitForCompletion();
```
