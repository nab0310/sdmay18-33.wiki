# Modifications

---

Hello and welcome to the mess that is our modifications to QGroundControl. At the end of this page I hope you have enough knowledge to be able to modify the code on your own!

The majority of our modifications to stock QGroundControl were centered around the way it handles MAVLink messages. 

Here is a quick overview of the structure:

![QGC Overview](/uploads/1a7d3a64fdc5bcc30d2351e32c2c818c/QGCMap.png)

All of the MAVLink messages in QGC come in through the MAVLinkProtocol class. This class in particular uses the [Slots and Signals Design Pattern](http://doc.qt.io/qt-5/signalsandslots.html) in QT. The only thing you need to know about these is that  every time a Signal is thrown, the corresponding Slot method activates, even across classes! This is how we kept major modifications to existing code down.

*Quick Note: The Signals and Slots must have the same arguments passed to them.*

Here are the steps with the relevant code snippets. 

1. Declare the signal and slot in their respective files.

 In MAVLinkProtocol.h:
``
signals:
void gotMessageToSendToOutput(mavlink_message_t message);
``
In mavlinkexporter.h:
``
public slots:
    void sendMessageToDecoder(mavlink_message_t message);
``
2. Connect the signal and slot.
``
    connect(this, &MAVLinkProtocol::gotMessageToSendToOutput, new MAVLinkExporter(), &MAVLinkExporter::sendMessageToDecoder);
``
3. Call the slot in MAVLinkProtocol.cc
``
emit gotMessageToSendToOutput(message);
``

This setup will allow us to call the ``sendMessageToDecoder`` method whenever we emit the ``gotMessageToSendToOutput`` signal.

For more help and a walkthrough of how to export more or different information out of QGroundControl, please visit the [MAVLinkExporter Help](MAVLinkExporterHelp) page.