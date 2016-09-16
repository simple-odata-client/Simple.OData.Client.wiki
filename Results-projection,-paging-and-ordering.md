Simple.OData.Client supports all standard OData query modifiers that can be used to control number of rows and columns fetched during the request execution.
***
### Retrieve ProductID for all products
_Untyped syntax_
<pre>
var products = await client
    .For("Products")
    .Select("ProductID")
    .FindEntriesAsync();
Assert.True(products.First()["ProductID"] > 0);
Assert.False(products.First().ContainsKey("ProductName"));
</pre>
_Typed syntax_
<pre>
var products = await client
    .For&lt;Products&gt;()
    .Select(x =&gt; x.ProductID)
    .FindEntriesAsync();
Assert.True(products.First().ProductID > 0);
</pre>
_Dynamic syntax_
<pre>
IEnumerable&lt;dynamic&gt; products = await client
    .For(x.Products)
    .Select(x.ProductID)
    .FindEntriesAsync();
Assert.True(products.First().ProductID > 0);
</pre>
Request URI: **GET Products?$select=ProductID**
***
### Retrieve only the first row from the Products collection
_Untyped syntax_
<pre>
var products = await client
    .For("Products")
    .Top(1)
    .FindEntriesAsync();
Assert.Equal(1, products.Count());
</pre>
_Typed syntax_
<pre>
var products = await client
    .For&lt;Products&gt;()
    .Top(1)
    .FindEntriesAsync();
Assert.Equal(1, products.Count());
</pre>
_Dynamic syntax_
<pre>
var products = await client
    .For("Products")
    .Top(1)
    .FindEntriesAsync();
Assert.Equal(1, products.Count());
</pre>
Request URI: **GET Products?$top=1**
***
### Retrieve all except the first row from the Products collection
_Untyped syntax_
<pre>
var products = await client
    .For("Products")
    .Skip(1)
    .FindEntriesAsync();
Assert.Equal(76, products.Count());
</pre>
_Typed syntax_
<pre>
var products = await client
    .For&lt;Products&gt;()
    .Skip(1)
    .FindEntriesAsync();
Assert.Equal(76, products.Count());
</pre>
_Dynamic syntax_
<pre>
var products = await client
    .For(x.Products)
    .Skip(1)
    .FindEntriesAsync();
Assert.Equal(76, products.Count());
</pre>
Request URI: **GET Products?$skip=1**
***
### Skip two and retrieve one row from the Products collection
_Untyped syntax_
<pre>
var products = await client
    .For("Products")
    .Skip(2)
    .Top(1)
    .FindEntriesAsync();
Assert.Equal(1, products.Count());
</pre>
_Typed syntax_
<pre>
var products = await client
    .For&lt;Products&gt;()
    .Skip(2)
    .Top(1)
    .FindEntriesAsync();
Assert.Equal(1, products.Count());
</pre>
_Dynamic syntax_
<pre>
IEnumerable&lt;dynamic&gt; products = await client
    .For(x.Products)
    .Skip(2)
    .Top(1)
    .FindEntriesAsync();
Assert.Equal(1, products.Count());
</pre>
Request URI: **GET Products?$skip=2&$top=1**
***
### Retrieve all products ordered by product name
_Untyped syntax_
<pre>
var products = await client
    .For("Products")
    .OrderBy("ProductName")
    .FindEntriesAsync();
Assert.Equal("Alice Mutton", products.First()["ProductName"]);
</pre>
_Typed syntax_
<pre>
var products = await client
    .For&lt;Products&gt;()
    .OrderBy(x =&gt; x.ProductName)
    .FindEntriesAsync();
Assert.Equal("Alice Mutton", products.First().ProductName);
</pre>
_Dynamic syntax_
<pre>
IEnumerable&lt;dynamic&gt; products = await client
    .For(x.Products)
    .OrderBy(x.ProductName)
    .FindEntriesAsync();
Assert.Equal("Alice Mutton", products.First().ProductName);
</pre>
Request URI: **GET Products?$orderby=ProductName**
***
### Retrieve all products ordered descending by product name
_Untyped syntax_
<pre>
var products = await client
    .For("Products")
    .OrderByDescending("ProductName")
    .FindEntriesAsync();
Assert.Equal("Zaanse koeken", products.First()["ProductName"]);
</pre>
_Typed syntax_
<pre>
var products = await client
    .For&lt;Products&gt;()
    .OrderByDescending(x =&gt; x.ProductName)
    .FindEntriesAsync();
Assert.Equal("Zaanse koeken", products.First().ProductName);
</pre>
_Dynamic syntax_
<pre>
IEnumerable&lt;dynamic&gt; products = await client
    .For(x.Products)
    .OrderByDescending(x.ProductName)
    .FindEntriesAsync();
Assert.Equal("Zaanse koeken", products.First().ProductName);
</pre>
Request URI: **GET Products?$orderby=ProductName%20desc**
***
### Retrieve product names in descending order
_Untyped syntax_
<pre>
var products = await client
    .For("Products")
    .OrderByDescending("ProductName")
    .Select("ProductName")
    .FindEntriesAsync();
Assert.Equal("Zaanse koeken", products.First()["ProductName"]);
</pre>
_Typed syntax_
<pre>
var products = await client
    .For&lt;Products&gt;()
    .OrderByDescending(x =&gt; x.ProductName)
    .Select(x => x.ProductName)
    .FindEntriesAsync();
Assert.Equal("Zaanse koeken", products.First().ProductName);
</pre>
_Dynamic syntax_
<pre>
IEnumerable&lt;dynamic&gt; products = await client
    .For(x.Products)
    .OrderByDescending(x.ProductName)
    .Select(x.ProductName)
    .FindEntriesAsync();
Assert.Equal("Zaanse koeken", products.First().ProductName);
</pre>
Request URI: **GET Products?$orderby=ProductName%20desc&$select=ProductName**
***
See also:  
[[Retrieving data]]  
