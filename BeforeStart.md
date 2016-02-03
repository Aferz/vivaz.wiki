## Nested objects
Vivaz is powerful enough to navigate througt objects the way you expect. This means if you have this:
```javascript
var data = [
    {
        id: 1,
        name: 'Alex',
        car: {
            brand: 'Hyundai',
            model: 'i30'
        }
    }
]
```

You can filter, order by, group by or select every single field using dot notation:
```javascript
var result = Vivaz( data ).where( 'car.brand', 'Hyundai' ).orderBy( 'car.model' ).get();
```