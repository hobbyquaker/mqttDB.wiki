## What are Views?

With views you can...

* Filter the documents in your database to find those relevant for a specific purpose.
* Extract data from your documents and present it in a specific order.
* Build indexes to find documents by any value or structure that resides in them.
* Make all sorts of calculations on the data in your documents.

This is loosely inspired by [CouchDB](http://couchdb.apache.org/) and [MapReduce](https://en.wikipedia.org/wiki/MapReduce), but this is _not_ a _"real"_ MapReduce implementation - we're _not_ talking about "Big Data" here.


## Create Views

You can create _views_ that publish an array of objects that match certain criteria by publishing a _map_ function body, an optional _reduce_ function nody and an optional MQTT wildcard _filter_ to the `db/query/<view-id>` topic. The map and reduce functions can be any valid Javascript code, if you want to add something to the view you have to call the `emit` function. In the map function `this` refers to the document, the function is then executed once per document to compose the view. After the _map_ function was applied to all documents the optional _reduce_ function is called and can work on the result. The _reduce_ function gets the result array of the map execution in the variable `result` and has to use the `return` statement.

See [Detailed View Examples](View-Examples).

Beside the possibility to select documents with a map script you can also use the property `filter` to match documents ids to an MQTT wildcard. Example payload for a view that includes only documents with an id starting with `hue/lights`: `{"filter": "hue/lights/#", "map": "return this._id"}`


## Delete Views

You can delete a view by publishing an empty string on `db/query/<view-id>`.


## How Views are Composed

If any change on the database happens all views are re-composed, so - continuing the above example - if you add another document with `"type": "light"` _mqttDB_ will immediately re-compose all views and then publish the updated views with the new member. 

The views are composed in separate worker processes, _mqttDB_ will by default spawn as many workers as CPU cores are available. 

The map and reduce scripts are executed in a minimal sandbox, so you don't have access to Node.js globals like e.g. `console` or `require`. The documents in the workers are frozen, so no change on the database contents is possible by the map and reduce scripts.

You can adjust a compromise between memory usage and view composing performance by setting a lower/higher number of worker processes. More workers: faster view composition, less workers: lower memory consumption. See [a few words about _mqttDB_ Performance](Performance) also.


---

Proceed to [View Examples](View-Examples).
