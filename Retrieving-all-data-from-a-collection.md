Simple.Data method **All** is used to retrieve all data from a collection.

Retrieve all products:  
Request URI: **Products**
<pre>IEnumerable&lt;dynamic&gt; products = _db.Products.All();
Assert.NotEmpty(products);</pre>

Retrieve all order details using different naming convention for OrderDetails collection:  
Request URI: **OrderDetails**
<pre>IEnumerable&lt;dynamic&gt; orderDetails = _db.Order_Details.All();
Assert.NotEmpty(orderDetails);</pre>

Retrieve product total count:  
Request URI: **Products/$count**
<pre>var count = _db.Products.All().Count();
Assert.True(count > 0);</pre>

Retrieve all products with total count and take the first row in a single operation:  
Request URI: **Products?$top=1&$inlinecount=allpages**
<pre>Promise&lt;int&gt; count;
IEnumerable&lt;dynamic&gt; products = _db.Products.All().WithTotalCount(out count).Take(1);
Assert.NotEmpty(products);
Assert.True(count > 1);</pre>

***
See also:  
[[Retrieving data]]  
[Simple.Data documentation for All](http://simplefx.org/simpledata/docs/pages/Retrieve/Commands/All.html)