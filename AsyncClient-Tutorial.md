<h2>A tutorial for how to use the backdoor listener and asynchronous client.</h2>

The server has a back door listener that can receive messages from a non-rendering client.  You just need to follow a few steps.

First you want to make sure you enable the backdoor listener when running the server.

```java

java -jar mpeServer.jar -listener -screens3

```

Make sure you use a different port than the main port (it will default to 9003, but you can change it with " -listenPort9005").

Then you make a completely new Processing sketch (or command line java app) that has an AsyncClient object:

```java

AsyncClient client;

```

Initialize it with the server and whatever port you picked.

```java
// For testing locally
client = new AsyncClient("localhost",9003);
```

Then, whenever you want, send a message.  It could be information from a sensor, a microphone or just some protocol you make up!  The message will find its way to all of your clients.  The code looks like this:

```java
public void mousePressed() {
  client.broadcast("Your message here!");
}
```