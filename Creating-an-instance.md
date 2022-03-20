```javascript
const { 
   keyword, 
   result, 
   renderResult 
} = new dddd.Search(data, options);
```

<br/>

### Arguments
#### data   
search source data

- required
- type: array

#### options   
config extends options

- type: object
- default: `{}`


<details>
   <summary>search config options</summary>
   <br/>
   <b>queryStringKey</b>
   <p>search keyword query string key</p>
   <ul>
      <li>type: string</li>
      <li>default: <code>'q'</code></li>
   </ul>
   <br />
   <b>fields</b>
   <p>search target fields</p>
   <ul>
      <li>type: array</li>
      <li>default: <code>['title', 'content', 'category', 'sub_category', 'tags']</code></li>
   </ul>
</details>

<details>
   <summary>render options</summary>
   <br/>
   <b>hasCustomRenderFunction</b>
   <p>custom render function availability</p>
   <ul>
      <li>type: boolean</li>
      <li>default: <code>false</code></li>
   </ul>
   <br />
   <b>resultSelector.template</b>
   <p>search result template block selector</p>
   <ul>
      <li>type: string</li>
      <li>default: <code>'#template-post-list'</code></li>
   </ul>
   <br />
   <b>resultSelector.container</b>
   <p>target container selector to render search results</p>
   <ul>
      <li>type: string</li>
      <li>default: <code>'#postSection'</code></li>
   </ul>
</details>






<br/>

### Return
| name | type | description |
|---|:---:|:--|
| `keyword` | string | search keyword in query string |
| `result` | array | search result array |
| `renderResult` | function | search result render function using default template middleware |
