<h2>A tutorial for how to set up an asynchronous client.</h2>

<h3>What is an asynchronous client and why would I want/need one?</h3>
Async clients are applications that can send and receive messages to the mpe server, but don't need to stay in lock-step with other clients (aka "Rendering clients.) They are useful as controllers for taking in user or data inputs (camera, sound, keyboard, mouse, feeds, sms messages) and sending them to the rendering clients via the mpe server. Async clients are just a variant of the same code behind the rendering clients, so it's simply a matter of changing the settings as defined by an XML file.

Then you make a completely new Processing sketch (or command line java app) with the same TCPClient object you've been using to make your rendering clients:

```java
// A client object
TCPClient client;

```

In setup(), initialize the Client object.  Here, a settings XML file is required.  This file tells the client what its local dimensions are, as well as its location within the master dimensions.  # indicates a comment and end all lines with a semi-colon (and no spaces!) Here is an example:

```xml
<settings>
	<id>555</id>
	<name>an asynch client</name>  <!-- optional -->
        <!-- Server address. Localhost for testing. -->
	<server>
		<ip>localhost</ip>
		<port>9002</port> 
	</server>
        <!-- IMPORTANT!!! Set to true to make this an async client. -->
	<asynchronous>true</asynchronous>
        <!-- IMPORTANT!!! Set to true if you would like to also receive data from server. -->
	<asynchreceive>false</asynchreceive>
	<verbose>false</verbose>
</settings>
```

Once you've created the XML file, you can make the client object in setup() and start it!

```java

  // make a new Client using an XML file
  client = new TCPClient(this, "asynch.xml");
  client.start();
  
```

Then, whenever you want, send a message.  It could be information from a sensor, a microphone or just some protocol you make up!  The message will find its way to all of your clients.  The code looks like this:

```java
public void mousePressed() {
  client.broadcast("Your message here!");
}
```
Note: If you are broadcasting messages from inside the draw() loop, be sure to throttle the rate at which you broadcast (~ once per second) or you may run into errors. If you're running at 60fps, it would look something like this:

```java
if(frameCount%60 == 0.0f)
   client.broadcast("Your message here!";		
```

If you would like to receive data from the server, make sure you set asynchreceive to tru in your XML file and add a dataEvent() to your sketch.

```java
//--------------------------------------
    // asynchreceive must be set to true in
    // asynch.xml to receive data here
    public void dataEvent(TCPClient c) {
    	println("Raw message: " + c.getRawMessage());
    	if (c.messageAvailable()) {
    		String[] msgs = c.getDataMessage();
    		for (int i = 0; i < msgs.length; i++) {
    			println("Parsed message: " + msgs[i]);
    		}
    	}
    	
    }
```

Note: The converse is true as well. If asynchreceive is set to true in the xml file, you must have a dataEvent() in your sketch.