---
title: /licenses/:id
excerpt: ''
api:
  file: snipe-it-v6-api.json
  operationId: licensesid
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
> 🚧 NOTE:
>
> Although the GET payload uses `product_key` in the results, you will want to use the `serial` field when sending POST/PUT/PATCH requests to the licenses endpoint.

```javascript
$.get('http://yoursite.com/test/' + id, function(data) {
    console.log(data);
});
```
