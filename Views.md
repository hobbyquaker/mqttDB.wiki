# Example Views 

These examples operate on the Data created by [create-example-data.js](../tree/master/test/create-example-data.js)

#### Get all moons and their planet in alphabetical order

[[images/planets-moons.png]]


#### Get all planets and count their moons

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


#### Get all planets and count their moons, output as array, order by descending moon count

[[images/moon-count-array-sort.png]]