Simple.Data method **All** is used to retrieve all data from a collection.
***
### Retrieve all products
<pre>
IEnumerable&lt;dynamic&gt; products = _db.Products.All();
Assert.NotEmpty(products);
</pre>
Request URI: **GET Products**
***
### Retrieve all order details using different naming convention for OrderDetails collection
<pre>
IEnumerable&lt;dynamic&gt; orderDetails = _db.Order_Details.All();
Assert.NotEmpty(orderDetails);
</pre>
Request URI: **GET OrderDetails**
***
### Retrieve product total count
<pre>
var count = _db.Products.All().Count();
Assert.True(count > 0);
</pre>
Request URI: **GET Products/$count**
***
### Retrieve all products with total count and take the first row in a single operation
<pre>
Promise&lt;int&gt; count;
IEnumerable&lt;dynamic&gt; products = _db.Products.All().WithTotalCount(out count).Take(1);
Assert.NotEmpty(products);
Assert.True(count > 1);
</pre>
Request URI: **GET Products?$top=1&$inlinecount=allpages**
***
See also:  
[[Retrieving data]]  
[Simple.Data documentation for All](http://simplefx.org/simpledata/docs/pages/Retrieve/Commands/All.html)