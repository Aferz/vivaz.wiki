To handle your query records stupidly easy, Vivaz offers an outstanding Collection object. (Based on the awesome **Laravel** Collection Class)

**Note**: All methods listed below support dot notation.

Example data:

```javascript
var data = [
    { 
        id: 1,
        name: 'Alex',
        car: {
            brand: 'Hyundai',
            model: 'i30'
        },
        money: '5000',
        birhtdate: '1991-08-29'
    }, 
    { 
        id: 2,
        name: 'Tamara',
        car: {
            brand: 'Audi',
            model: 'A1'
        },
        money: '10000',
        birhtdate: '1985-02-02'
    },
    { 
        id: 3,
        name: 'Celia',
        car: {
            brand: 'Audi',
            model: 'A3'
        },
        money: '15000',
        birhtdate: '1972-01-29'
    }
]
```

### .all()
Returns all the records on the collection.
```javascript
var result = collection.all();

// [ { id: 1, name: 'Alex', ... }, { id: 2, name: 'Tamara', ... }, { id: 3, name: 'Celia', ... } ]
```

### .avg()
Returns the average value of the given field value.
```javascript
var result = collection.avg( 'money' );

// 10000
```

### .contains()
Check if collection has given property "key: value".
```javascript
var result = collection.contains( 'name', 'Peter' );

// false
```

### .count()
Return the number of records of the collection.
```javascript
var result = collection.count();

// 3
```

### .each()
Iterate over the collection passing a callback.
```javascript
var result = collection.each( function( element, index )
{

} );
```
**Note**: if callback return false, iteration is stopped.

### .first()
Return the first element of the collection.
```javascript
var result = collection.first();

// { id: 1, name: 'Alex', ... }
```

### .last()
Return the first element of the collection.
```javascript
var result = collection.last();

// { id: 3, name: 'Celia', ... }
```

### .max()
Return the max number in given field of the collection.
```javascript
var result = collection.max( 'money' );

// 15000
```

### .maxDate()
Return the max date in given field of the collection. ( Works with native Date object )
```javascript
var result = collection.max( 'birthdate' );

// 1991-08-29

### .min()
Return the min number in given field of the collection.
```javascript
var result = collection.min( 'money' );

// 5000
```
Return the min date in given field of the collection. ( Works with native Date object )
```javascript
var result = collection.min( 'birthdate' );

// 1991-08-29

### .minDate()
Return the max number in given field of the collection.
```javascript
var result = collection.max( 'money' );

// 15000
```
Return the max date in given field of the collection. ( Works with native Date object )
```javascript
var result = collection.max( 'birthdate' );

// 1972-01-29
```

### .pluck()
### .pop()
### .random()
### .search()
### .shift()
### .sortByField()
### .sortByFieldDesc()
### .splice()
### .spliceByValue()
### .sum()
### .toJson()
### .update()
### .updateByField()