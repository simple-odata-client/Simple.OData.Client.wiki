### Find all products with product category 1
<pre>
var x = ODataFilter.Expression;
var products = _client
    .From("Products")
    .Filter(x.CategoryID == 1)
    .FindEntries();
Assert.NotEmpty(products);
</pre>
Request URI: **GET Products?$filter=CategoryID+eq+1**
***
### Find all products with the length of name equal to 4
<pre>
var x = ODataFilter.Expression;
var products = _client
    .From("Products")
    .Filter(x.ProductName.Length() == 4)
    .FindEntries();
Assert.NotEmpty(products);
</pre>
Request URI: **GET Products?$filter=length(ProductName)+eq+4**
***
See also:  
[[Retrieving data]]  
