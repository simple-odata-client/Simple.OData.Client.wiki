Every OData collection must define a key that consists of a single or multiple properties and can be used for entry lookup and addressing links between different OData collections. Simple.Data method **Get** is used for key-based collection lookup.

***
### Lookup a row by single numeric key
<pre>
var product = _db.Products.Get(1);
Assert.Equal("Chai", product.ProductName);
</pre>
Request URI: **GET Products(1)**
***
### Lookup a row by single string key
<pre>
var customer = _db.Customers.Get("ALFKI");
Assert.Equal("ALFKI", customer.CustomerID);
</pre>
Request URI: **GET Customers(%27ALFKI%27)**
***
### Lookup a row by compound key
<pre>
var orderDetails = _db.OrderDetails.Get(10248, 11);
Assert.Equal(10248, orderDetails.OrderID);
</pre>
Request URI: **GET Order_Details(OrderID%3d1%2cProductID%3d1)**
***
See also:  
[[Retrieving data]]  
Simple.Data documentation for [Get](http://simplefx.org/simpledata/docs/pages/Retrieve/Commands/Get.html)