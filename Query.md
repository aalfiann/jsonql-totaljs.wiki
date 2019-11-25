`Sorry, we still on progress to update this documentation. Actually you can learn from unit test while waiting for this documentation to be done.`

> [< Back to home](https://github.com/aalfiann/jsonql-totaljs/wiki)

---

### CRUD function :
- [select](#select)
- [insert](#insert)
- [update](#update)
- [modify](#modify)
- [delete](#delete)

### Query features :
- [fields](#fields)
- [join](#join)
- [where](#where)
- [between](#between)
- [search](#search)
- [fulltext](#fulltext)
- [regexp](#regexp)
- [sort](#sort)
- [take](#take)
- [skip](#skip)
- [random](#random)
- [day](#day)
- [month](#month)
- [year](#year)
- [in](#in)
- [notin](#notin)
- [page](#page)
- [paginate](#paginate)
- [scalar](#scalar)
- [query](#query)

---

### select
Like in RDBMS, `select` is for selecting the data.

Required property for `select` :
- **from** : name of data table.

Example:
```javascript
var query = [
  {
    select:{
      from:'data_user'
    }
  }
];
```

### insert
Like in RDBMS, insert will add new data into the table.

Required property for `insert` :
- **into** {string} : name of data table.
- **values** {array} : object to insert into table.

Example
```javascript
var query = [
  {
    insert:{
      into:'data_user',
      values:[
        // add new data here
      ] 
    }
  }
];
```

### update
Like in RDBMS, update will updating for data but you have to carefully because this will replace all old object with the new object.

Required property for `update` :
- **from** {string} : name of data table.
- **where** {array} : where clause for update.
- **set** {object} : new object for update.

Example:
```javascript
var query = [
  {
    update: {
      from:'data_user',
      where:[
        ['name','==','aziz']
      ],
      set:{
        id:'1',
        name:'aziz alfian'
      }
    }
  }
];
```

### modify
Modify is similar with update but the difference is, this will replace old object with the new object only.

Required property for `update` :
- **from** {string} : name of data table.
- **where** {array} : where clause for update.
- **set** {object} : new object for update.

Example:
```javascript
var query = [
  {
    modify: {
      from:'data_user',
      where:[
        ['name','==','aziz']
      ],
      set:{
        name:'aziz alfian'
      }
    }
  }
];
```

