Simple.Data OData adapter supports all stanard OData query modifiers that can be used to control number of rows and columns fetched during the request execution.
***
### Retrieve ProductID for all products
<pre>
IEnumerable&lt;dynamic&gt; products = _db.Products.All()
    .Select(_db.Products.ProductID);
Assert.True(products.First().ProductID > 0);
Assert.Throws&lt;RuntimeBinderException&gt;(() => products.First().ProductName);
</pre>
Request URI: **GET Products?$select=ProductID**
***
### Retrieve only the first row from the Products collection
<pre>
IEnumerable&lt;dynamic&gt; products = _db.Products.All()
    .Take(1);
Assert.Equal(1, products.Count());
</pre>
Request URI: **GET Products?$top=1**
***
### Retrieve all except the first row from the Products collection
<pre>
IEnumerable&lt;dynamic&gt; products = _db.Products.All()
    .Skip(1);
Assert.Equal(76, products.Count());
</pre>
Request URI: **GET Products?$skip=1**
***
### Skip two and retrieve one row from the Products collection
<pre>
IEnumerable&lt;dynamic&gt; products = _db.Products.All()
    .Skip(2)
    .Take(1);
Assert.Equal(1, products.Count());
</pre>
Request URI: **GET Products?$skip=2&$top=1**
***
### Retrieve all products ordered by product name
<pre>
IEnumerable&lt;dynamic&gt; products = _db.Products.All()
    .OrderBy(_db.Products.ProductName);
Assert.Equal("Alice Mutton", products.First().ProductName);
</pre>
Request URI: **GET Products?$orderby=ProductName**
***
### Retrieve all products ordered descending by product name
<pre>
IEnumerable&lt;dynamic&gt; products = _db.Products.All()
    .OrderByDescending(_db.Products.ProductName);
Assert.Equal("Zaanse koeken", products.First().ProductName);
</pre>
Request URI: **GET Products?$orderby=ProductName%20desc**
***
### Retrieve product names in descending order
<pre>
IEnumerable&lt;dynamic&gt; products = _db.Products.All()
    .OrderByDescending(_db.Products.ProductName)
    .Select(_db.Products.ProductName);
Assert.Equal("Zaanse koeken", products.First().ProductName);
</pre>
Request URI: **GET Products?$orderby=ProductName%20desc&$select=ProductName**
***
See also:  
[[Retrieving data]]  
[Simple.Data documentation for Select](http://simplefx.org/simpledata/docs/pages/Retrieve/ColumnSelection.html)  
[Simple.Data documentation for Order](http://simplefx.org/simpledata/docs/pages/Retrieve/OrderingResults.html)  