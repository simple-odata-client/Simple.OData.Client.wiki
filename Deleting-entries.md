Simple.Data method **Delete** is used to create new entries in OData collections.
***
### Delete a product by specifying it's name
OData supports deletions only by resource key, so in case the entry is identified by non-key properties, the adapter first issue HTTP GET request to retrieve entry's key value and then invokes HTTP DELETE request with the key value.
<pre>
var product = _db.Products.Insert(ProductName: "Test1", UnitPrice: 18m);
product = _db.Products.FindByProductName("Test1");
Assert.NotNull(product);
_db.Products.Delete(ProductName: "Test1");
product = _db.Products.FindByProductName("Test1");
Assert.Null(product);
</pre>
**GET** request URI: **Products?$filter=ProductName+eq+%27Test1%27**  
**DELETE** request URI: Products(ProductID=84)
***
See also:  
[[Modifying data]]  
Simple.Data documentation for [Delete](http://simplefx.org/simpledata/docs/pages/Modify/DeletingData.html)