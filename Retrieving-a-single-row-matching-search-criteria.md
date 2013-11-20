### Find a product with the given name
_Untyped syntax_
<pre>
var products = _client
    .For("Products")
    .Filter("ProductName+eq+%27Chai%27")
    .FindEntry();
Assert.Equal("Chai", product["ProductName"]);
</pre>
_Typed syntax_
<pre>
var products = _client
    .For&lt;Products&gt;()
    .Filter(x =&gt; x.ProductName == "Chai")
    .FindEntry();
Assert.Equal("Chai", product.ProductName);
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
var products = _client
    .For(x.Products)
    .Filter(x.ProductName == "Chai")
    .FindEntry();
Assert.Equal("Chai", product.ProductName);
</pre>
Request URI: **GET Products?$filter=ProductName+eq+%27Chai%27**
***
### Find a product with the given category and supplier
_Untyped syntax_
<pre>
var products = _client
    .For("Products")
    .Filter("CategoryID+eq+1+and+SupplierID+eq+1")
    .FindEntry();
Assert.Equal("Chai", product["ProductName"]);
</pre>
_Typed syntax_
<pre>
var products = _client
    .For&lt;Products&gt;()
    .Filter(x =&gt; x.CategoryID == 1 && x.SupplierID == 1)
    .FindEntry();
Assert.Equal("Chai", product.ProductName);
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
var products = _client
    .For("Products")
    .Filter(x.CategoryID == 1 && x.SupplierID == 1)
    .FindEntry();
Assert.Equal("Chai", product.ProductName);
</pre>
Request URI: **GET Products?$filter=CategoryID+eq+1+and+SupplierID+eq+1**
***
See also:  
[[Retrieving data]]  
