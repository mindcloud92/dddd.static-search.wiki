```javascript
const { 
   keyword, 
   result, 
   renderResult 
} = new dddd.Search(data, options);
```

<br/>

### Arguments
<span style="color:red;background:blue;">required</span> `data`



`options`
- optional

<br/>

### Return
| name | type | description |
|---|:---:|:--|
| `keyword` | String | search keyword in query string |
| `result` | Array | search result array |
| `renderResult` | Function | search result render function using default template middleware |
