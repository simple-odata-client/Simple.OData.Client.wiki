In addition to expanding results with associated data it's possible to navigate to linked entries directly, without fetching it's relationship principle. The relationship must be defined in OData service schema.
***
### Find all products associated with a category with the given name
_Untyped syntax_
<pre>
var products = client
    .For("Categories")
    .Filter("Category%2fCategoryName+eq+%27Beverages%27")
    .NavigateTo("Products")
    .FindEntries();
Assert.NotEmpty(products);
</pre>
_Typed syntax_
<pre>
var products = client
    .For&lt;Categories&gt;()
    .Filter(x =&gt; x.CategoryName == "Beverages")
    .NavigateTo&lt;Products&gt;()
    .FindEntries();
Assert.NotEmpty(products);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var products = client
    .For("Categories")
    .Filter(x.CategoryName == "Beverages")
    .NavigateTo(x.Products)
    .FindEntries();
Assert.NotEmpty(products);
</pre>
Request URI: **GET Products?$filter=Category%2fCategoryName+eq+%27Beverages%27**
***
### Find all employees for a superior with the given name
_Untyped syntax_
<pre>
var x = ODataFilter.Expression;
var employees = client
    .For("Employees")
    .Filter("Superior/FirstName+eq+%27Nancy%27 and Superior/LastName+eq+%27Davolio%27")
    .FindEntries();
Assert.NotEmpty(employees);
</pre>
_Typed syntax_
<pre>
var employees = client
    .For&lt;Employees&gt;()
    .Filter(x =&gt; x.Superior.FirstName == "Andrew" && x.Superior.LastName == "Fuller")
    .FindEntries();
Assert.NotEmpty(employees);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var employees = client
    .For(x.Employees)
    .Filter(x.Superior.FirstName == "Andrew" && x.Superior.LastName == "Fuller")
    .FindEntries();
Assert.NotEmpty(employees);
</pre>
Request URI: **GET Employees?$filter=Superior/FirstName+eq+%27Nancy%27 and Superior/LastName+eq+%27Davolio%27**
***
### Find all orders for an employee with the given name
_Untyped syntax_
<pre>
var x = ODataFilter.Expression;
var orders = client
    .For("Employees")
    .Filter("Employee/FirstName+eq+%27Andrew%27 and Employee/LastName+eq+%27Fuller%27")
    .NavigateTo("Orders")
    .FindEntries();
Assert.NotEmpty(orders);
</pre>
_Typed syntax_
<pre>
var orders = client
    .For&lt;Employees&gt;()
    .Filter(x =&gt; x.FirstName == "Andrew" && x.LastName == "Fuller")
    .NavigateTo&lt;Orders&gt;()
    .FindEntries();
Assert.NotEmpty(orders);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var orders = client
    .For(x.Employees)
    .Filter(x.FirstName == "Andrew" && x.LastName == "Fuller")
    .NavigateTo(x.Orders)
    .FindEntries();
Assert.NotEmpty(orders);
</pre>
Request URI: **GET Orders?$filter=Employee/FirstName+eq+%27Andrew%27 and Employee/LastName+eq+%27Fuller%27**
***
### Find all orders for a customer identified by key
_Untyped syntax_
<pre>
var orders = client
    .For("Customer")
    .Key("ALFKI")
    .NavigateTo("Orders")
    .FindEntries();
Assert.NotEmpty(orders);
</pre>
_Typed syntax_
<pre>
var orders = client
    .For&lt;Customers&gt;()
    .Key("ALFKI")
    .NavigateTo&lt;Orders&gt;()
    .FindEntries();
Assert.NotEmpty(orders);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var orders = client
    .For(x.Customers)
    .Key("ALFKI")
    .NavigateTo(x.Orders)
    .FindEntries();
Assert.NotEmpty(orders);
</pre>
Request URI: **GET Customers('ALFKI')/Orders**
***
### Find all order details for an order identified by key
_Untyped syntax_
<pre>
var orderDetails = client
    .For("Orders")
    .Key(10952)
    .NavigateTo("OrderDetails")
    .FindEntries();
Assert.NotEmpty(orderDetails);
</pre>
_Typed syntax_
<pre>
var orderDetails = client
    .For&lt;Orders&gt;()
    .Key(10952)
    .NavigateTo&lt;OrderDetails&gt;()
    .FindEntries();
Assert.NotEmpty(orderDetails);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var orderDetails = client
    .For(x.Orders)
    .Key(10952)
    .NavigateTo(x.OrderDetails)
    .FindEntries();
Assert.NotEmpty(orderDetails);
</pre>
Request URI: **GET Orders(10952)/OrderDetails**
***
### Find all employee's subordinates
_Untyped syntax_
<pre>
var subordinates = client
    .For("Employees")
    .Key(2)
    .NavigateTo("Subordinates")
    .FindEntries();
Assert.NotEmpty(subordinates);
</pre>
_Typed syntax_
<pre>
var subordinates = client
    .For&lt;Employees&gt;()
    .Key(2)
    .NavigateTo(x =&gt; x.Subordinates)
    .FindEntries();
Assert.NotEmpty(subordinates);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var subordinates = client
    .For(x.Employees)
    .Key(2)
    .NavigateTo(x.Subordinates)
    .FindEntries();
Assert.NotEmpty(subordinates);
</pre>
Request URI: **GET Employees(1)/Subordinates**
***
### Find a superior for an employee identified by key
_Untyped syntax_
<pre>
var superior = client
    .For("Employees")
    .Key(1)
    .NavigateTo("Superior")
    .FindEntry();
Assert.NotNull(superior);
</pre>
_Typed syntax_
<pre>
var superior = client
    .For&lt;Employees&gt;()
    .Key(1)
    .NavigateTo(x =&gt; x.Superior)
    .FindEntry();
Assert.NotNull(superior);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var superior = client
    .For(x.Employees)
    .Key(1)
    .NavigateTo(x.Superior)
    .FindEntry();
Assert.NotNull(superior);
</pre>
Request URI: **GET Employees(1)/Superior**
***
### Find a superior for an employee identified by EmployeeID
_Untyped syntax_
<pre>
var superior = client
    .For("Employees")
    .Filter("Employees(1)/Superior")
    .NavigateTo("Superior")
    .FindEntry();
Assert.Equal(2, superior.EmployeeID);
</pre>
_Typed syntax_
<pre>
var superior = client
    .For&lt;Employees&gt;()
    .Filter(x =&gt; x.EmployeeID == 1)
    .NavigateTo(x =&gt; x.Superior)
    .FindEntry();
Assert.Equal(2, superior.EmployeeID);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var superior = client
    .For(x.Employees)
    .Filter(x.EmployeeID == 1)
    .NavigateTo(x.Superior)
    .FindEntry();
Assert.Equal(2, superior.EmployeeID);
</pre>
Request URI: **GET Employees(1)/Superior**
***
See also:  
[[Expanding results with linked entries]]  
[[Retrieving data]]  