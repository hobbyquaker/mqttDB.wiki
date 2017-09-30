<img align="left" src="https://raw.githubusercontent.com/wiki/hobbyquaker/mqttDB/images/logo.png">

This is a NoSQL Database, to be precise: a JSON Document Store with MQTT interface, CouchDB/MapReduce inspired Views,
implemented in Node.js. (Yeah, Buzzword Bingo! 🤠)

---

_Note that this project is not associated with or endorsed by http://mqtt.org_

## Intention

It's intended to be used as a database for storing metadata in systems that use MQTT as message bus.

One could ask:
> Why don't you just use CouchDB, MongoDB, Postgres, _you name it_, ...?

I built a lot of MQTT interfaces - let's call them _xy2mqtt_ - following the [mqtt-smarthome architectural proposal](https://github.com/mqtt-smarthome/mqtt-smarthome). These interfaces are connecting a multitude of different devices to an MQTT broker and are the building blocks of my smart home automation system. In the past the system had no knowledge of the device types and their specific characteristics, there was just a bunch of unordered MQTT topics that demand different payloads and values to control a device. 
To be able to e.g. automatically create a user interface for these devices the need for some metadata arose, the system has to know which devices exist, what they can do, if they belong to some room, which ui controls can be used to control them, on which topics they are publishing/subscribing and what payloads and values they expect. This metadata has to be stored somewhere, this is where _mqttDB_ comes in. Because I didn't want to enlarge the _xy2mqtt_ daemons by implementing another extra protocol for the database, I decided to just stick to MQTT. I think this approach is more simplistic and convenient for me and fits better to the [mqtt-smarthome](https://github.com/mqtt-smarthome/mqtt-smarthome) approach where MQTT is the one and only message bus that connects everything.

## What is special about mqttDB?

The main difference to other databases is that a client does not have to explicitly query for documents or views, the client just subscribes to the documents/views that are of interest and any updates of these documents and views are published to MQTT by _mqttDB_ and reach the clients in the usual MQTT "push manner".


## Everything fine? No downsides with that approach?

Uhm. Depends. Due to the fact that _mqttDB_ just uses retained MQTT messages to publish all documents and views you have to be aware that this might put high load and memory consumption on your MQTT broker. Also _mqttDB_ itself isn't really efficient, see the [Section Performance](Performance) also. _mqttDB_ isn't designed for storing gigabytes of data or millions of documents, I had a few thousand documents in mind that are rarely changing. You should find out for yourself if it can deliver sufficient performance for your use case.

[Next: Install](https://github.com/hobbyquaker/mqttDB/wiki/Install)
