### Find a product with the given name
_Untyped syntax_
<pre>
var products = await _client
    .For("Products")
    .Filter("ProductName+eq+%27Chai%27")
    .FindEntryAsync();
Assert.Equal("Chai", product["ProductName"]);
</pre>
_Typed syntax_
<pre>
var products = await _client
    .For&lt;Products&gt;()
    .Filter(x =&gt; x.ProductName == "Chai")
    .FindEntryAsync();
Assert.Equal("Chai", product.ProductName);
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
var products = await _client
    .For(x.Products)
    .Filter(x.ProductName == "Chai")
    .FindEntryAsync();
Assert.Equal("Chai", product.ProductName);
</pre>
Request URI: **GET Products?$filter=ProductName+eq+%27Chai%27**
***
### Find a product with the given category and supplier
_Untyped syntax_
<pre>
var products = await _client
    .For("Products")
    .Filter("CategoryID+eq+1+and+SupplierID+eq+1")
    .FindEntryAsync();
Assert.Equal("Chai", product["ProductName"]);
</pre>
_Typed syntax_
<pre>
var products = await _client
    .For&lt;Products&gt;()
    .Filter(x =&gt; x.CategoryID == 1 && x.SupplierID == 1)
    .FindEntryAsync();
Assert.Equal("Chai", product.ProductName);
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
var products = await _client
    .For("Products")
    .Filter(x.CategoryID == 1 && x.SupplierID == 1)
    .FindEntryAsync();
Assert.Equal("Chai", product.ProductName);
</pre>
Request URI: **GET Products?$filter=CategoryID+eq+1+and+SupplierID+eq+1**
***
See also:  
[[Retrieving data]]  
