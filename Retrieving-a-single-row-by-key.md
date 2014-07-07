Every OData collection must define a key that consists of a single or multiple properties and can be used for entry lookup and addressing links between different OData collections.
***
### Lookup a row by single numeric key
_Untyped syntax_
<pre>
var product = await client
    .For("Products")
    .Key(1)
    .FindEntryAsync();
Assert.Equal("Chai", product["ProductName"]);
</pre>
_Typed syntax_
<pre>
var product = await client
    .For&lt;Products&gt;()
    .Key(1)
    .FindEntryAsync();
Assert.Equal("Chai", product.ProductName);
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
var product = await client
    .For(x.Products)
    .Key(1)
    .FindEntryAsync();
Assert.Equal("Chai", product.ProductName);
</pre>
Request URI: **GET Products(1)**
***
### Lookup a row by single string key
_Untyped syntax_
<pre>
var customer = await client
    .For("Customers")
    .Key("ALFKI")
    .FindEntryAsync();
Assert.Equal("ALFKI", customer["CustomerID"]);
</pre>
_Typed syntax_
<pre>
var customer = await client
    .For&lt;Customers&gt;()
    .Key("ALFKI")
    .FindEntryAsync();
Assert.Equal("ALFKI", customer.CustomerID);
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
var customer = await client
    .For(x.Customers)
    .Key("ALFKI")
    .FindEntryAsync();
Assert.Equal("ALFKI", customer.CustomerID);
</pre>
Request URI: **GET Customers(%27ALFKI%27)**
***
### Lookup a row by compound key
_Untyped syntax_
<pre>
var orderDetails = await client
    .For("OrderDetails")
    .Key(10248, 11)
    .FindEntryAsync();
Assert.Equal(10248, orderDetails["OrderID"]);
</pre>
_Typed syntax_
<pre>
var orderDetails = await client
    .For&lt;OrderDetails&gt;()
    .Key(10248, 11)
    .FindEntryAsync();
Assert.Equal(10248, orderDetails.OrderID);
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
var orderDetails = await client
    .For(x.OrderDetails)
    .Key(10248, 11)
    .FindEntryAsync();
Assert.Equal(10248, orderDetails.OrderID);
</pre>
Request URI: **GET OrderDetails(OrderID%3d1%2cProductID%3d1)**
***
See also:  
[[Retrieving data]]  
