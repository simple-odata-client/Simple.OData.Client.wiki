**ODataClient.All** is used to retrieve all data from a collection.
***
### Retrieve all products
<pre>
var products = _client
    .From("Products")
    .FindEntries();
Assert.NotEmpty(products);
</pre>
Request URI: **GET Products**
***
### Retrieve product total count
<pre>
var count = _client
    .From("Products")
    .Count()
    .FindScalar();
Assert.True(count > 0);
</pre>
Request URI: **GET Products/$count**
***
### Retrieve all products with total count and take the first row in a single operation
<pre>
Promise&lt;int&gt; count;
var products = _client
    .From("Products")
    .FindEntries(true, out count);
Assert.NotEmpty(products);
Assert.True(count > 1);
</pre>
Request URI: **GET Products?$top=1&$inlinecount=allpages**
***
See also:  
[[Retrieving data]]  