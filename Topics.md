### Topics on which _mqttDB_ publishes

#### `db/connected`

Publishes `1` when _mqttDB_ is started and publishes `2` when all documents are published.

#### `db/rev`

Publishes the database revision number.

#### `db/doc/<id>`

All documents are published retained on these topics.

#### `db/view/<id>`

All views are published retained on these topics.

### Topics subscribed by _mqttDB_

#### `db/set/<id>`

Create, overwrite or delete a document. Payload has to be a JSON object, for deletion just publish an empty string.

#### `db/extend/<id>`

Extend a document (overwrite only given properties of the document).

#### `db/prop/<id>`

Set/create/delete document properties. Examples Payloads:

* `{"method":"set", "prop": "name", "val": "new name!"}`
* `{"method":"create", "prop": "name", "val": "new name!"}`
* `{"method":"del", "prop": "name"}`

You can use dot-Notation for `prop` to access nested properties.

In contrast to the `set` method `create` won't overwrite existing properties.

#### `db/query/<id>`

Create, overwrite or delete a view. Use an empty string payload to delete a view.
