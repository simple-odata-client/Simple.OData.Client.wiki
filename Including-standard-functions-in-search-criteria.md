OData protocol supports standard functions that can be included in search criteria.
***
### Find a product with the given name coverted to a lowercase format
_Untyped syntax_
<pre>
var product = await client
    .For("Products")
    .Filter("tolower(ProductName)+eq+%27chai%27")
    .FindEntryAsync();
Assert.Equal("Chai", product["ProductName"]);
</pre>
_Typed syntax_
<pre>
var product = await client
    .For&lt;Products&gt;()
    .Filter(x =&gt; x.ProductName.ToLower() == "chai")
    .FindEntryAsync();
Assert.Equal("Chai", product.ProductName);
</pre>
_Dynamic syntax_
</pre>
var x = ODataFilter.Expression;
var product = await client
    .For(x.Products)
    .Filter(x.ProductName.ToLower() == "chai")
    .FindEntryAsync();
Assert.Equal("Chai", product.ProductName);
</pre>
Request URI: **GET Products?$filter=tolower(ProductName)+eq+%27chai%27**
***
### Find products with the length of name equal to 4
_Untyped syntax_
<pre>
var products = await client
    .For("Products")
    .Filter("length(ProductName)+eq+4")
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
_Typed syntax_
<pre>
var x = ODataFilter.Expression;
var products = await client
    .For&lt;Products&gt;()
    .Filter(x =&gt; x.ProductName.Length() == 4)
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var products = await client
    .For(x.Products)
    .Filter(x.ProductName.Length() == 4)
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
Request URI: **GET Products?$filter=length(ProductName)+eq+4**
***
### Find products with the name starting with the given string
_Untyped syntax_
<pre>
var products = await client
    .For("Products")
    .Filter("startswith(ProductName%2c%27Ch%27)+eq+true")
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
_Typed syntax_
<pre>
var products = await client
    .For&lt;Products&gt;()
    .Filter(x =&gt; x.ProductName.StartsWith("Ch") == true)
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var products = await client
    .For(x.Products)
    .Filter(x.ProductName.StartsWith("Ch") == true)
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
Request URI: **GET Products?$filter=startswith(ProductName%2c%27Ch%27)+eq+true**
***
### Find products with the name containing the given string
_Untyped syntax_
<pre>
var products = await client
    .For("Products")
    .Filter("substringof(%27ai%27%2cProductName)+eq+true")
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
_Typed syntax_
<pre>
var products = await client
    .For&lt;Products&gt;()
    .Filter(x =&gt; x.ProductName.Contains("ai") == true)
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var products = await client
    .For(x.Products)
    .Filter(x.ProductName.Contains("ai") == true)
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
Request URI: **GET Products?$filter=substringof(%27ai%27%2cProductName)+eq+true**
***
### Find products with the name not containing the given string
_Untyped syntax_
<pre>
var products = await client
    .For("Products")
    .Filter("substringof(%27ai%27%2cProductName)+eq+false")
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
_Typed syntax_
<pre>
var products = await client
    .For&lt;Products&gt;()
    .Filter(x =&gt; x.ProductName.Contains("ai") == false)
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var products = await client
    .For(x.Products)
    .Filter(x.ProductName.Contains("ai") == false)
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
Request URI: **GET Products?$filter=substringof(%27ai%27%2cProductName)+eq+false**
***
### Find products with the name containing the given string at the specified position
_Untyped syntax_
<pre>
var products = await client
    .For("Products")
    .Filter("indexof(ProductName%2c%27ai%27)+eq+2")
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
_Typed syntax_
<pre>
var products = await client
    .For&lt;Products&gt;()
    .Filter(x =&gt; x.ProductName.IndexOf("ai") == 2)
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var products = await client
    .For(x.Products)
    .Filter(x.ProductName.IndexOf("ai") == 2)
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
Request URI: **GET Products?$filter=indexof(ProductName%2c%27ai%27)+eq+2**
***
### Alternative syntax for finding products with the name containing the given string at the specified position
_Untyped syntax_
<pre>
var products = await client
    .For("Products")
    .Filter("substring(ProductName%2c1)+eq+%27hai%27")
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
_Typed syntax_
<pre>
var products = await client
    .For&lt;Products&gt;()
    .Filter(x =&gt; x.ProductName.Substring(1) == "hai")
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var products = await client
    .For(x.Products)
    .Filter(x.ProductName.Substring(1) == "hai")
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
Request URI: **GET Products?$filter=substring(ProductName%2c1)+eq+%27hai%27**
***
See also:  
[[Retrieving data]]  
[OData URI conventions](http://www.odata.org/documentation/uri-conventions)