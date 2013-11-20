### Retrieve all products
_Untyped syntax_
<pre>
var products = _client
    .For("Products")
    .FindEntries();
Assert.NotEmpty(products);
</pre>
_Typed syntax_
<pre>
var products = _client
    .For&lt;Products&gt;()
    .FindEntries();
Assert.NotEmpty(products);
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
var products = _client
    .For(x =&gt; x.Products)
    .FindEntries();
Assert.NotEmpty(products);
</pre>
Request URI: **GET Products**
***
### Retrieve product total count
_Untyped syntax_
<pre>
var count = _client
    .For("Products")
    .Count()
    .FindScalar();
Assert.True(count > 0);
</pre>
_Typed syntax_
<pre>
var count = _client
    .For&lt;Products&gt;()
    .Count()
    .FindScalar();
Assert.True(count > 0);
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
var count = _client
    .For(x =&gt; x.Products)
    .Count()
    .FindScalar();
Assert.True(count > 0);
</pre>
Request URI: **GET Products/$count**
***
### Retrieve all products with total count and take the first row in a single operation
_Untyped syntax_
<pre>
Promise&lt;int&gt; count;
var products = _client
    .For("Products")
    .FindEntries(true, out count);
Assert.NotEmpty(products);
Assert.True(count > 1);
</pre>
_Typed syntax_
<pre>
Promise&lt;int&gt; count;
var products = _client
    .For&lt;Products&gt;()
    .FindEntries(true, out count);
Assert.NotEmpty(products);
Assert.True(count > 1);
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
Promise&lt;int&gt; count;
var products = _client
    .For(x =&gt; x.Products)
    .FindEntries(true, out count);
Assert.NotEmpty(products);
Assert.True(count > 1);
</pre>
Request URI: **GET Products?$top=1&$inlinecount=allpages**
***
See also:  
[[Retrieving data]]  