A brilliant way to organize your data.

### .orderBy()
Default order by clause. Order your data based on given field and direction.

Parameters:
* **field**: the field to order by.
* **direction**: the direction to order by. If not supplied, direction is 'asc'.

```javascript
var data = [ 
    { 
        id: 1, 
        name: 'Isaac', 
        birthdate: '1643-01-04', 
        swag: 99,
        study_fields: [ 'Gravity', 'Light', 'Motion' ],
        hasPet: undefined
    }, 
    { 
        id: 2, 
        name: 'Michael', 
        year: '1791-09-22', 
        swag: 87,
        study_fields: [ 'Electromagnetism', 'Electrochemistry' ],
        hasPet: true
    },
    { 
        id: 3, 
        name: 'Erwin', 
        year: '1887-08-12', 
        swag: 93,
        study_fields: [ 'Quantum Mechanics' ],
        hasPet: null
    },
];

var result = Vivaz( data ).orderBy( 'name', 'desc' );

// [ { id: 2, name: 'Michael', ... }, { id: 1, name: 'Isaac', ... }, { id: 3, name: 'Erwin', ... } ]
```

##### Similar methods
* **.orderByDesc()**: Orders data in descendant order.


### .orderByDate()
Order your data based on given field and direction casting field value in native Date objects.

Parameters:
* **field**: the field to order by.
* **direction**: the direction to order by. If not supplied, direction is 'asc'.

```javascript
var result = Vivaz( data ).orderByDate( 'birthdate' );

// [ { id: 1, name: 'Isaac', ... }, { id: 2, name: 'Michael', ... }, { id: 3, name: 'Erwin', ... } ]
```

##### Similar methods
* **.orderByDateDesc()**: Orders data in descendant order.