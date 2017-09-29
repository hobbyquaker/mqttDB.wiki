 ### Ids

The id of a document can be any string, slashes are allowed - only the mqtt wildcards `#` and `+` may not occur in the 
id. As the intended use of _mqttDB_ is to manage metadata that belongs to MQTT topics I suggest to just use the topic
that is described by the document as id.


### Create/overwrite a document

To create or overwrite a document with the id `hue/light/livingroom` you have to publish on the topic 
`db/set/hue/light/livingroom`. The payload has to be a JSON object, e.g. 
`{"type": "light", "name": "hue light livingroom"}`. As soon as the document was created the document itself is 
published retained on the topic `db/doc/hue/lights/livingroom`.


### Deletion of documents

To delete the document from the previous example just publish an empty string payload on `db/set/hue/lights/livingroom`. 

