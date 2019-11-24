`Sorry, we still on progress to update this documentation. Actually you can learn from unit test while waiting for this documentation to be done.`

Welcome to the `jsonql-totaljs` wiki!

## Table Of Contents
- [Get Started](#get-started)
- [Structure](#structure)


### Get Started
**Install with NPM**
```bash
$ npm install jsonql-totaljs
```

**Usage**
```javascript
const jsonql = require('jsonql-totaljs');
 
var q = [
    {
        select: {
            fields:['user_id','name'],
            from:'user',
            where:[
                ['name','==','budi']
            ]
        }
    }
];
 
// with callback
jsonql.query(q).exec(function(err,data) {
    console.log(data);        
});
 
// on top promise
jsonql.query(q).promise().then((data) => {
    console.log(data);        
});
```
>[Back to top](#table-of-contents)

### Structure
Query is using Json stucture so we can call it `JsonQL`. Every query must be inside array, so this will support to run multiple query as parallel in single execution.

Example multiple query
```javascript
var q = [
  {
    select: {
      from:'user',
      where:[
        ['name','==','wawan']
      ]
    }
  },
  {
    select: {
      from:'profile',
      where:[
        ['address','==','jakarta']
      ]
    }
  }
];

jsonql.query(q).exec(function(err,data) {
  console.log(data);
});
``` 
>[Back to top](#table-of-contents)
