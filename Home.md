Welcome to the `jsonql-totaljs` wiki!

`Sorry, we still on progress to update this documentation.`

## Table Of Contents
- [Get Started](#get-started)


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