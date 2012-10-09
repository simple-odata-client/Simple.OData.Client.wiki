Simple.Data method **FindAll** is used to retrieve all data that satisfy search criteria.
***
### Find all products with product category 1
<pre>
IEnumerable&lt;dynamic&gt; products = _db.Products.FindAll(_db.Products.ProductName.CategoryID == 1);
Assert.NotEmpty(products);
</pre>
Request URI: **GET Products?$filter=CategoryID+eq+1**
***
### Find all products with the length of name equal to 4
<pre>
IEnumerable&lt;dynamic&gt; products = _db.Products.FindAll(_db.Products.ProductName.Length() == 4);
Assert.NotEmpty(products);
</pre>
Request URI: **GET Products?$filter=length(ProductName)+eq+4**
***
See also:  
[[Retrieving data]]  
Simple.Data documentation for [FindAll](http://simplefx.org/simpledata/docs/pages/Retrieve/Commands/FindAll.html)