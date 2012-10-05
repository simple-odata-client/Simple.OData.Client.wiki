Simple.Data OData adapter supports all stanard OData query modifiers that can be used to control number of rows and columns fetched during the request execution.

Retrieve ProductID for all products:  
OData URI: ****
<pre>
IEnumerable&lt;dynamic&gt; products = _db.Products.All()
    .Select(_db.Products.ProductID);
Assert.True(products.First().ProductID > 0);
Assert.Throws<RuntimeBinderException>(() => products.First().ProductName);
</pre>
