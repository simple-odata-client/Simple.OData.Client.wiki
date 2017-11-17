### Find all products with product category equal to 1
_Untyped syntax_
<pre>
var products = await _client
    .For("Products")
    .Filter("CategoryID+eq+1")
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
_Typed syntax_
<pre>
var products = await _client
    .For&lt;Products&gt;()
    .Filter(x =&gt; x.CategoryID == 1)
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
var products = await _client
    .For(x.Products))
    .Filter(x.CategoryID == 1)
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
Request URI: **GET Products?$filter=CategoryID+eq+1**
***
### Find all products with the length of name equal to 4
_Untyped syntax_
<pre>
var products = await _client
    .For("Products")
    .Filter("length(ProductName)+eq+4")
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
_Typed syntax_
<pre>
var products = await _client
    .For&lt;Products&gt;()
    .Filter(x =&gt; x.ProductName.Length() == 4)
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var products = await _client
    .For(x.Products)
    .Filter(x.ProductName.Length() == 4)
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
Request URI: **GET Products?$filter=length(ProductName)+eq+4**
***
### Find the count of all products with the given name
_Untyped syntax_
<pre>
var x = ODataFilter.Expression;
var count = await _client
    .For("Products")
    .Filter("ProductName+eq+%27Chai%27")
    .Count()
    .FindScalarAsync();
Assert.Equal(1, count);
</pre>
_Typed syntax_
<pre>
var count = await _client
    .For&lt;Products&gt;()
    .Filter(x =&gt; x.ProductName == "Chai")
    .Count()
    .FindScalarAsync();
Assert.Equal(1, count);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var count = await _client
    .For(x.Products)
    .Filter(x.ProductName == "Chai")
    .Count()
    .FindScalarAsync();
Assert.Equal(1, count);
</pre>
Request URI: **GET Products/$count?$filter=ProductName+eq+%27Chai%27**
***
### Find all products with the given name and return its count together with results
_Untyped syntax_
<pre>
Promise&lt;int&gt; count;
var products = await _client
    .For("Products")
    .Filter("ProductName+eq+%27Chai%27")
    .FindEntriesAsync(true, out count);
Assert.NotEmpty(products);
Assert.Equal(1, count);
</pre>
_Typed syntax_
<pre>
var annotations = new ODataFeedAnnotations();
var products = await _client
    .For&lt;Products&gt;()
    .Filter(x =&gt; x.ProductName == "Chai")
    .FindEntriesAsync(annotations);
Assert.NotEmpty(products);
Assert.Equal(1, annotations.Count);
</pre>
_Dynamic syntax_
<pre>
Promise&lt;int&gt; count;
var x = ODataFilter.Expression;
var products = await _client
    .For(x.Products)
    .Filter(x.ProductName == "Chai")
    .FindEntriesAsync(true, out count);
Assert.NotEmpty(products);
Assert.Equal(1, count);
</pre>
Request URI: **GET Products?$filter=ProductName+eq+%27Chai%27&$inlinecount=allpages**
***
See also:  
[[Retrieving data]]  
