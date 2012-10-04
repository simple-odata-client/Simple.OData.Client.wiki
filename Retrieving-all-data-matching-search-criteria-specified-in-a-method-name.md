Simple.Data method **FindAllBy** is used to retrieve all data that satisfy search criteria.

Find all products with the given name:
<pre>
IEnumerable&lt;dynamic&gt; products = _db.Products.FindAllByProductName("Chai");
Assert.NotEmpty(products);
</pre>

Find all products with the given name using different naming convention:
<pre>
IEnumerable&lt;dynamic&gt; products = _db.Products.FindAllByProduct_Name("Chai");
Assert.NotEmpty(products);
</pre>

Find the count of all products with the given name:
<pre>
var count = _db.Products.FindAllByProductName("Chai").Count();
Assert.Equal(1, count);
</pre>

Find all products with the given name and return its count:
Promise&lt;int&gt; count;
IEnumerable&lt;dynamic&gt; products = _db.Products.FindAllByProductName("Chai").WithTotalCount(out count).Take(1);
Assert.NotEmpty(products);
Assert.Equal(1, count);

***
See also:  
Simple.Data documentation for [FindAll](http://simplefx.org/simpledata/docs/pages/Retrieve/Commands/FindAllBy.html)