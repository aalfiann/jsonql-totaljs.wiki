`Sorry, we still on progress to update this documentation. Actually you can learn from unit test while waiting for this documentation to be done.`

> [< Back to home](https://github.com/aalfiann/jsonql-totaljs/wiki)

---

`jsonql-totaljs` Query is support with :
- [select](#select)
- [insert](#insert)
- [update](#update)
- [modify](#modify)
- [delete](#delete)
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

### select
Like in RDBMS, `select` is for selecting the data.

Example:
```javascript
var query = [
  {
    select:{
      from:'',
      where:'',
      
    }
  }
];
```

### insert
Like in RDBMS, insert will add new data into the table.

Example
```javascript
var query = [
  {
    insert:{
      into:'',
      values:[
        // add new data here
      ] 
    }
  }
];
```