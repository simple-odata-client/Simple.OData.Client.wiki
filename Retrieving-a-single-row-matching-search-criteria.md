### Find a product with the given name
<pre>
var x = ODataFilter.Expression;
var products = _client
    .From("Products")
    .Filter(x.ProductName == "Chai")
    .FindEntry();
Assert.Equal("Chai", product["ProductName"]);
</pre>
Request URI: **GET Products?$filter=ProductName+eq+%27Chai%27**
***
### Find a product with the given category and supplier
<pre>
var x = ODataFilter.Expression;
var products = _client
    .From("Products")
    .Filter(x.CategoryID == 1 && x.SupplierID == 1)
    .FindEntry();
Assert.Equal("Chai", product["ProductName"]);
</pre>
Request URI: **GET Products?$filter=CategoryID+eq+1+and+SupplierID+eq+1**
***
See also:  
[[Retrieving data]]  
