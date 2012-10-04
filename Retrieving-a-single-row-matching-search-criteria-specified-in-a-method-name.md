Simple.Data method **FindBy** is used to retrieve all data that satisfy search criteria.

Find a products with the given name:  
OData URI: **Products?$filter=ProductName+eq+%27Chai%27**
<pre>
var product = _db.Products.FindAllByProductName("Chai");
Assert.Equal("Chai", product.ProductName);
</pre>

Find a products with the given name using different naming convention:  
OData URI: **Products?$filter=ProductName+eq+%27Chai%27**
<pre>
var product = _db.Products.FindAllByProduct_Name("Chai");
Assert.Equal("Chai", product.ProductName);
</pre>

***
See also:  
Simple.Data documentation for [FindBy](http://simplefx.org/simpledata/docs/pages/Retrieve/Commands/FindBy.html)