Simple.Data method **Find** is used to retrieve all data that satisfy search criteria.

Find a product with the given name:
<pre>
var product = _db.Products.Find(_db.Products.ProductName == "Chai");
Assert.Equal("Chai", product.ProductName);
</pre>

Find a product with the given category and supplier:
<pre>
var product = _db.Products.Find(_db.Products.CategoryID == 1 && _db.Products.SupplierID == 1);
Assert.Equal("Chai", product.ProductName);
</pre>

Find a product with the given name coverted to a lowercase format:
<pre>
var product = _db.Products.Find(_db.Products.ProductName.ToLower() == "chai");
Assert.Equal("Chai", product.ProductName);
</pre>

Find a product with the length of name equal to 4:
<pre>
var product = _db.Products.Find(_db.Products.ProductName.Length() == 4);
Assert.NotEmpty(products);
</pre>

Find a product with the name starting with the given string:
<pre>
var product = _db.Products.Find(_db.Products.ProductName.StartsWith("Ch") == true);
Assert.NotEmpty(products);
</pre>

Find a product with the name containing the given string:
<pre>
var product = _db.Products.Find(_db.Products.ProductName.Contains("ai") == true);
Assert.NotEmpty(products);
</pre>

Find a product with the name not containing the given string:
<pre>
var product = _db.Products.Find(_db.Products.ProductName.Contains("ai") == false);
Assert.NotEmpty(products);
</pre>

Find a product with the name containing the given string at the specified position:
<pre>
var product = _db.Products.Find(_db.Products.ProductName.IndexOf("ai") == 2);
Assert.NotEmpty(products);
</pre>

Alternative syntax for finding a product with the name containing the given string at the specified position:
<pre>
var product = _db.Products.Find(_db.Products.ProductName.Substring(1) == "hai");
Assert.NotEmpty(products);
</pre>

***
See also:  
Simple.Data documentation for [Find](http://simplefx.org/simpledata/docs/pages/Retrieve/Commands/Find.html)