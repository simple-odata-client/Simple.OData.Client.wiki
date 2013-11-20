Simple.OData.Client supports all stanard OData query modifiers that can be used to control number of rows and columns fetched during the request execution.
***
### Retrieve ProductID for all products
_Untyped syntax_
<pre>
var products = client
    .For("Products")
    .Select("ProductID")
    .FindEntries();
Assert.True(products.First()["ProductID"] > 0);
Assert.False(products.First().ContainsKey("ProductName"));
</pre>
_Typed syntax_
<pre>
var products = client
    .For&lt;Products&gt;()
    .Select(x =&gt; x.ProductID)
    .FindEntries();
Assert.True(products.First().ProductID > 0);
</pre>
_Dynamic syntax_
<pre>
IEnumerable&lt;dynamic&gt; products = client
    .For(x.Products)
    .Select(x.ProductID)
    .FindEntries();
Assert.True(products.First().ProductID > 0);
</pre>
Request URI: **GET Products?$select=ProductID**
***
### Retrieve only the first row from the Products collection
_Untyped syntax_
<pre>
var products = client
    .For("Products")
    .Top(1)
    .FindEntries();
Assert.Equal(1, products.Count());
</pre>
_Typed syntax_
<pre>
var products = client
    .For&lt;Products&gt;()
    .Top(1)
    .FindEntries();
Assert.Equal(1, products.Count());
</pre>
_Dynamic syntax_
<pre>
var products = client
    .For("Products")
    .Top(1)
    .FindEntries();
Assert.Equal(1, products.Count());
</pre>
Request URI: **GET Products?$top=1**
***
### Retrieve all except the first row from the Products collection
_Untyped syntax_
<pre>
var products = client
    .For("Products")
    .Skip(1)
    .FindEntries();
Assert.Equal(76, products.Count());
</pre>
_Typed syntax_
<pre>
var products = client
    .For&lt;Products&gt;()
    .Skip(1)
    .FindEntries();
Assert.Equal(76, products.Count());
</pre>
_Dynamic syntax_
<pre>
var products = client
    .For(x.Products)
    .Skip(1)
    .FindEntries();
Assert.Equal(76, products.Count());
</pre>
Request URI: **GET Products?$skip=1**
***
### Skip two and retrieve one row from the Products collection
_Untyped syntax_
<pre>
var products = client
    .For("Products")
    .Skip(2)
    .Top(1)
    .FindEntries();
Assert.Equal(1, products.Count());
</pre>
_Typed syntax_
<pre>
var products = client
    .For&lt;Products&gt;()
    .Skip(2)
    .Top(1)
    .FindEntries();
Assert.Equal(1, products.Count());
</pre>
_Dynamic syntax_
<pre>
IEnumerable&lt;dynamic&gt; products = client
    .For(x.Products)
    .Skip(2)
    .Top(1)
    .FindEntries();
Assert.Equal(1, products.Count());
</pre>
Request URI: **GET Products?$skip=2&$top=1**
***
### Retrieve all products ordered by product name
_Untyped syntax_
<pre>
var products = client
    .For("Products")
    .OrderBy("ProductName")
    .FindEntries();
Assert.Equal("Alice Mutton", products.First()["ProductName"]);
</pre>
_Typed syntax_
<pre>
var products = client
    .For&lt;Products&gt;()
    .OrderBy(x =&gt; x.ProductName)
    .FindEntries();
Assert.Equal("Alice Mutton", products.First().ProductName);
</pre>
_Dynamic syntax_
<pre>
IEnumerable&lt;dynamic&gt; products = client
    .For(x.Products)
    .OrderBy(x.ProductName)
    .FindEntries();
Assert.Equal("Alice Mutton", products.First().ProductName);
</pre>
Request URI: **GET Products?$orderby=ProductName**
***
### Retrieve all products ordered descending by product name
_Untyped syntax_
<pre>
var products = client
    .For("Products")
    .OrderByDescending("ProductName")
    .FindEntries();
Assert.Equal("Zaanse koeken", products.First()["ProductName"]);
</pre>
_Typed syntax_
<pre>
var products = client
    .For&lt;Products&gt;()
    .OrderByDescending(x =&gt; x.ProductName)
    .FindEntries();
Assert.Equal("Zaanse koeken", products.First().ProductName);
</pre>
_Dynamic syntax_
<pre>
IEnumerable&lt;dynamic&gt; products = client
    .For(x.Products)
    .OrderByDescending(x.ProductName)
    .FindEntries();
Assert.Equal("Zaanse koeken", products.First().ProductName);
</pre>
Request URI: **GET Products?$orderby=ProductName%20desc**
***
### Retrieve product names in descending order
_Untyped syntax_
<pre>
var products = client
    .For("Products")
    .OrderByDescending("ProductName")
    .Select("ProductName")
    .FindEntries();
Assert.Equal("Zaanse koeken", products.First()["ProductName"]);
</pre>
_Typed syntax_
<pre>
var products = client
    .For&lt;Products&gt;()
    .OrderByDescending(x =&gt; x.ProductName)
    .Select(x => x.ProductName)
    .FindEntries();
Assert.Equal("Zaanse koeken", products.First().ProductName);
</pre>
_Dynamic syntax_
<pre>
IEnumerable&lt;dynamic&gt; products = client
    .For(x.Products)
    .OrderByDescending(x.ProductName)
    .Select(x.ProductName)
    .FindEntries();
Assert.Equal("Zaanse koeken", products.First().ProductName);
</pre>
Request URI: **GET Products?$orderby=ProductName%20desc&$select=ProductName**
***
See also:  
[[Retrieving data]]  
