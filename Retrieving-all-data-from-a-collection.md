### Retrieve all products
<pre>
// Untyped syntax
var products = _client
    .For("Products")
    .FindEntries();
Assert.NotEmpty(products);

// Typed syntax
var products = _client
    .For&lt;Products&gt;()
    .FindEntries();

// Dynamic syntax
var x = ODataDynamic.Expression;
var products = _client
    .For(x =&gt; x.Products)
    .FindEntries();
</pre>
Request URI: **GET Products**
***
### Retrieve product total count
<pre>
// Untyped syntax
var count = _client
    .For("Products")
    .Count()
    .FindScalar();
Assert.True(count > 0);

// Typed syntax
var count = _client
    .For&ltProducts&gt()
    .Count()
    .FindScalar();

// Dynamic syntax
var x = ODataDynamic.Expression;
var count = _client
    .For(x =&gt; x.Products)
    .Count()
    .FindScalar();
</pre>
Request URI: **GET Products/$count**
***
### Retrieve all products with total count and take the first row in a single operation
<pre>
// Untyped syntax
Promise&lt;int&gt; count;
var products = _client
    .For("Products")
    .FindEntries(true, out count);
Assert.NotEmpty(products);
Assert.True(count > 1);

// Typed syntaxPromise&lt;int&gt; count;
var products = _client
    .For&ltProducts&gt()
    .FindEntries(true, out count);

// Dynamic syntax
Promise&lt;int&gt; count;
var products = _client
    .For(x =&gt; x.Products)
    .FindEntries(true, out count);
</pre>
Request URI: **GET Products?$top=1&$inlinecount=allpages**
***
See also:  
[[Retrieving data]]  