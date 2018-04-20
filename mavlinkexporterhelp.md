# MAVLinkExporter Help

---

Hello and welcome to the mess that is the MAVLinkExporter Class. At this point I don't really know why your here.

If you haven't read it go back and read the [Modifications page](QGC_Modification) you should do so, I will be moving on assuming that you have comprehended all of that so far.

## Overview

*Quick Review* 

- We have the Signal ``gotMessageToSendToOutput`` which passes our message to the Slot ``sendMessageToDecoder``

- This Slot then, is the entry point for all the MAVLink Messages in our class.

The first thing we need to do when we get a message is to find out what message it is, thats what ``msgInfo->name`` does. Once we have the name we can proceed.

We decided to look at a couple message types that suited our needs, [here](http://mavlink.org/messages/common) is the whole list of MAVLink messages if you want to add more functionality in the future.

The messages we went with were: 

- HOME POSITION
- BATTERY STATUS
- HEARTBEAT
- ALTITUDE
- VFR HUD
- GLOBAL POSITION INT

The main part of this class is the ``emitFieldValue`` which is a method that takes the MAVLink message and gets all of the fields in it and puts it in a JSONObject. From there we create a JSON object from the fields and the message name with the ``createJsonObject`` function. We then send it to over Bluetooth with the ``sendJsonObjectOverSocket`` method.

## Adding a new Message to export

If you want to add a new message to export you'll have to edit the if statement in sendMessageToDecoder. Here is the relevant code block, 

``if(name.compare("BATTERY_STATUS") == 0 ||
       name.compare("HEARTBEAT") == 0 ||
       name.compare("ALTITUDE") == 0 ||
       name.compare("VFR_HUD") == 0 ||
       name.compare("GLOBAL_POSITION_INT") == 0)
``

This if statement checks if the message we are receiving is one that we care about. Then after this you will need to add another else if block to the ``createJsonObject`` method to parse your new mavlink message. You can still use ``sendJsonObjectOverSocket`` to send your new packet, just be sure to follow the format we specify in the other blocks of the code. 