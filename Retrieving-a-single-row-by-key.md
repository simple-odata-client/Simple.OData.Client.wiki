Every OData collection must define a key that consists of a single or multiple properties and can be used for entry lookup and addressing links between different OData collections. Simple.Data method **Get** is used for key-based collection lookup.

Lookup a row by single numeric key:  
Request URI: **Products(1)**
<pre>
var product = _db.Products.Get(1);
Assert.Equal("Chai", product.ProductName);
</pre>

Lookup a row by single string key:  
Request URI: **Customers(%27ALFKI%27)**
<pre>
var customer = _db.Customers.Get("ALFKI");
Assert.Equal("ALFKI", customer.CustomerID);
</pre>

Lookup a row by compound key:  
Request URI: **Order_Details(OrderID%3d1%2cProductID%3d1)**
<pre>
var orderDetails = _db.OrderDetails.Get(10248, 11);
Assert.Equal(10248, orderDetails.OrderID);
</pre>

***
See also:  
[[Retrieving data]]  
Simple.Data documentation for [Get](http://simplefx.org/simpledata/docs/pages/Retrieve/Commands/Get.html)