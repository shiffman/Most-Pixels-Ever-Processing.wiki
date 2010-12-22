How to set up Eclipse with Dropbox for MPE.

<h2>Introduction</h2>

One of the main annoyances with MPE development on multiple systems is keeping the code identical on all machines. One way of doing this is using a source control system, committing and checking out code every time a change is made. However, this takes a lot of time and "dirties" the repository, which in good practice should be reserved for working revisions, not tests.

This tutorial will show an alternative, using Dropbox to keep the code in sync automatically on all machines. This can be used in conjunction with a source control system, which can now be used appropriately.

This is trickier than it would be with non-MPE projects because all our files need to be the same except for the .ini file (which sets each client's ID and position).

<h2>Installing and Setting up Dropbox</h2>

 1. Register for an account [[here|https://www.getdropbox.com/ here]].
 1. [[Download|[https://www.getdropbox.com/install]] and install Dropbox on all your machines. Just follow the instructions, it's pretty simple.
 1. Go to your Dropbox folder on one of the machines and create a subfolder called _Eclipse_. We'll use this as a workspace extension, where we will keep synched projects.

<h2>Creating your project</h2>

 1. On one of the machines, open Eclipse and create a new MPE project in your regular workspace. Follow the instructions on EclipseTutorial if you don't know how to do this. Don't worry about making anything complete at this point, you just want to have something that runs in MPE.
 1. Once that is done, delete the project from the workspace, but make sure _Delete project contents on disk_ is *unchecked*.
 1. Navigate to your Eclipse workspace in the Finder (or file explorer if you're on a non-Mac OS) and move the folder of the project you just deleted to the _Eclipse_ folder in your Dropbox.
 1. Go back in Eclipse, then select _File / Import... / General / Existing Projects into Workspace_ from the menu.
 1. After clicking _Next_, browse to your project folder in the Dropbox next to the _Select root directory:_ heading. Your project should appear in the list and be checked. Make sure _Copy projects into workspace_ is *unchecked* and click _Finish_.
 1. Repeat the last 2 steps on all the other machines. The project will already be in the Dropbox as it is linked with the first machine.

<h2>Creating the INI file</h2>

 1. In Eclipse, select to _File / New... / Project / General / Project_ from the menu.
 1. After clicking _Next_, name your project something like _mpe-shared_ and make sure _Use default location_ is *checked* so that it creates the project in your workspace. Click _Finish_.
 1. Right-click on the project you just created in the _Package Explorer_ and select _New / File_. Call the file something like _mpeConfig.ini_. This will be the .INI configuration file for this machine. If you don't know what to put in here, have a look at Step 3 on EclipseTutorial.
 1. Repeat steps 1-3 on the other machines, keeping the .INI file name the *same*. Make sure you set _id_, _localScreenSize_, and _localLocation_ accordingly for each one.
 1. In Eclipse, find the line where you create your TCPClient/UDPClient and change the path to the .INI file you just created. This path should be relative as it has to be the same on all machines, so it will probably look something like _../../../eclipse-workspace/mpe-shared/mpeConfig.ini_.
 1. Save that file. If everything is linked properly, the files on the other machines should update automatically!

You can also grab the ID number dynamically without using the INI file, something like:

```java

  Enumeration<NetworkInterface> en = NetworkInterface.getNetworkInterfaces();
  NetworkInterface intf = en.nextElement();
  Enumeration<InetAddress> enumIpAddr = intf.getInetAddresses();
  String ip = enumIpAddr.nextElement().toString();
  String sid = ip.substring(ip.length()-1,ip.length());
  id = Integer.parseInt(sid);
  System.out.println("Found the ID: "+ id);

```

And that's it! You should be able to run the server and all the clients and everything should work properly. You can also now modify the code on either machine and the other ones will update themselves automagically.