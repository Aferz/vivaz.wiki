Select fields to display has never been so easy:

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

var result = Vivaz( data ).select( 'name', 'swag' ).get();

// [ { name: 'Isaac', swag: 99 }, { name: 'Michael', swag: '87' }, , { name: 'Erwin', swag: '93' } ]
```

As in group by clause, if you want group by multiple fields:
* .select( 'path.to.field1', 'path.to.field2', 'field3' )
* .select( [ 'path.to.field1', 'path.to.field2', 'field3' ] )

**Note**: By default, selected fields are '*'.