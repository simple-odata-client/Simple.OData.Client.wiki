Simple.Data method **Find** is used to retrieve all data that satisfy search criteria.

Find a product with the given name:  
Request URI: **Products?$filter=ProductName+eq+%27Chai%27**
<pre>
var product = _db.Products.Find(_db.Products.ProductName == "Chai");
Assert.Equal("Chai", product.ProductName);
</pre>

Find a product with the given category and supplier:  
Request URI: **Products?$filter=CategoryID+eq+1+and+SupplierID+eq+1**
<pre>
var product = _db.Products.Find(_db.Products.CategoryID == 1 && _db.Products.SupplierID == 1);
Assert.Equal("Chai", product.ProductName);
</pre>

***
See also:  
[[Retrieving data]]  
Simple.Data documentation for [Find](http://simplefx.org/simpledata/docs/pages/Retrieve/Commands/Find.html)