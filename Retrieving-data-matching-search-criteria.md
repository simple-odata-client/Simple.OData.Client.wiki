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
### Find the count of all products with the given name
<pre>
var x = ODataFilter.Expression;
var count = _client
    .From("Products")
    .Filter(x.ProductName == "Chai")
    .Count()
    .FindScalar();
Assert.Equal(1, count);
</pre>
Request URI: **GET Products/$count?$filter=ProductName+eq+%27Chai%27**
***
### Find all products with the given name and return its count together with results
<pre>
Promise&lt;int&gt; count;
var x = ODataFilter.Expression;
var products = _client
    .From("Products")
    .Filter(x.ProductName == "Chai")
    .FindEntries(true, out count);
Assert.NotEmpty(products);
Assert.Equal(1, count);
</pre>
Request URI: **GET Products?$filter=ProductName+eq+%27Chai%27&$top=1&$inlinecount=allpages**
***
See also:  
[[Retrieving data]]  
