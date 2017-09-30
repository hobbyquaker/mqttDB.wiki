## What are Views?

With views you can...

* Filter the documents in your database to find those relevant for a specific purpose.
* Extract data from your documents and present it in a specific order.
* Building indexes to find documents by any value or structure that resides in them.
* Make all sorts of calculations on the data in your documents.

This is loosely inspired by [CouchDB](http://couchdb.apache.org/) and [MapReduce](https://en.wikipedia.org/wiki/MapReduce), but this is _not_ a _"real"_ MapReduce implementation - we're _not_ talking about "Big Data" here.

Views could also be described as something like the counterpart to the `SELECT ... WHERE ... GROUP BY ... ORDER BY ...` statements of a SQL Database.


## Create Views

You can create _views_ that publish an array of objects that match certain criteria by publishing a _map_ function, an optional _reduce_ function and an optional _filter_ to the `db/query/<view-id>` topic. The map and reduce functions can be any valid Javascript code, if you want to add something to the view you just have to emit it. In the map function `this` refers to the document, the function is then applied to all documents to compose the view. After the _map_ function was applied to all documents the optional _reduce_ function is called and can work on the result.

Example: Publish the payload `{"map": "if (this.type === 'light') emit(this._id)"}` on the topic `db/query/lights` to create a view "lights" that contains the ids of all objects that have a `type` property with the value `light`. 
As soon as the view is created _mqttDB_ publishes on `db/view/lights`, with the above example this would result in
following payload:
```json
{
  "result": ["hue/light/livingroom"],
  "length": 1,
  "_rev": 0
}
```
Beside the possibility to select documents with a map script you can also use the property `filter` to match documents ids to an mqtt-style wildcard. Example payload: 
`{"filter": "hue/lights/#", "map": "if (this.type === 'color light') return this._id"}`

## Delete Views

You can delete a view by publishing an empty string on `db/query/<view-id>`.


## How Views are Composed

If any change on the database happens all views are re-composed, so - continuing the above example - if you add another document with `"type": "light"` _mqttDB_ will immediately re-compose all views and then publish the updated views with the new member. 

The views are composed in separate worker processes, _mqttDB_ will by default spawn as many workers as CPU cores are available. 

The map and reduce scripts are executed in a minimal sandbox, so you don't have access to Node.js globals like e.g. `console` or `require`. The documents in the workers are frozen, so no change on the database contents is possible by the map and reduce scripts.

You can adjust a compromise between memory usage and view composing performance by setting a lower/higher number of worker processes. More workers: faster view composition, less workers: lower memory consumption. See [a few words about _mqttDB_ Performance](Performance) also.


# Example Views 

These examples operate on data created by [create-example-data.js](../tree/master/test/create-example-data.js).

## Get all moons and their planet in alphabetical order

Map
```javascript
if (this.type === 'Moon') {
    emit({name: this.name, planet: this.planet})
}
```

Reduce
```javascript
return result.sort((a, b) => a.name.localeCompare(b.name))
```

[[images/planets-moons.png]]


## Get the biggest moon of all planets

Map
```javascript
if (this.type === 'Moon') {
  emit({
    name: this.name,
    diameter: this.diameter,
    planet: this.planet
  })
}
```

Reduce
```javascript
const out = {};

result.forEach(moon => {
    if (!out[moon.planet] || moon.diameter > out[moon.planet].diameter) {
        out[moon.planet] = {name: moon.name, diameter: moon.diameter}
    }
});

return out;
```

[[images/moon-biggest.png]]


## Get all planets and count their moons

Map
```javascript
if (this.type === 'Moon') {
  emit(this.planet)
}
```

Reduce
```javascript
return result.reduce((acc, curr) => {
  acc[curr] = (acc[curr] || 0) + 1
  return acc
}, {})
```

[[images/moon-count.png]]


## Get all planets and count their moons, output as array, order by descending moon count

Map
```javascript
if (this.type === 'Moon') {
    emit(this.planet)
}
```

Reduce
```javascript
const count = result.reduce((acc, curr) => {
    acc[curr] = (acc[curr] || 0) + 1
    return acc
}, {})

return Object.keys(count)
	.map(planet => ({planet, moons: count[planet]}))
	.sort((a, b) => a.moons < b.moons)
```

[[images/moon-count-array-sort.png]]
