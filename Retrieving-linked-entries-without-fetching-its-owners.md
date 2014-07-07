In addition to expanding results with associated data it's possible to navigate to linked entries directly, without fetching it's relationship principle. The relationship must be defined in OData service schema.
***
### Find all products associated with a category with the given name
_Untyped syntax_
<pre>
var products = await client
    .For("Categories")
    .Filter("CategoryName+eq+%27Beverages%27")
    .NavigateTo("Products")
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
_Typed syntax_
<pre>
var products = await client
    .For&lt;Categories&gt;()
    .Filter(x =&gt; x.CategoryName == "Beverages")
    .NavigateTo&lt;Products&gt;()
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var products = await client
    .For("Categories")
    .Filter(x.CategoryName == "Beverages")
    .NavigateTo(x.Products)
    .FindEntriesAsync();
Assert.NotEmpty(products);
</pre>
Request URI: **GET Products?$filter=Category%2fCategoryName+eq+%27Beverages%27**
***
### Find all employees for a superior with the given name
_Untyped syntax_
<pre>
var x = ODataFilter.Expression;
var employees = await client
    .For("Employees")
    .Filter("Superior/FirstName+eq+%27Nancy%27 and Superior/LastName+eq+%27Davolio%27")
    .FindEntriesAsync();
Assert.NotEmpty(employees);
</pre>
_Typed syntax_
<pre>
var employees = await client
    .For&lt;Employees&gt;()
    .Filter(x =&gt; x.Superior.FirstName == "Andrew" && x.Superior.LastName == "Fuller")
    .FindEntriesAsync();
Assert.NotEmpty(employees);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var employees = await client
    .For(x.Employees)
    .Filter(x.Superior.FirstName == "Andrew" && x.Superior.LastName == "Fuller")
    .FindEntriesAsync();
Assert.NotEmpty(employees);
</pre>
Request URI: **GET Employees?$filter=Superior/FirstName+eq+%27Nancy%27 and Superior/LastName+eq+%27Davolio%27**
***
### Find all orders for an employee with the given name
_Untyped syntax_
<pre>
var x = ODataFilter.Expression;
var orders = await client
    .For("Employees")
    .Filter("FirstName+eq+%27Andrew%27 and LastName+eq+%27Fuller%27")
    .NavigateTo("Orders")
    .FindEntriesAsync();
Assert.NotEmpty(orders);
</pre>
_Typed syntax_
<pre>
var orders = await client
    .For&lt;Employees&gt;()
    .Filter(x =&gt; x.FirstName == "Andrew" && x.LastName == "Fuller")
    .NavigateTo&lt;Orders&gt;()
    .FindEntriesAsync();
Assert.NotEmpty(orders);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var orders = await client
    .For(x.Employees)
    .Filter(x.FirstName == "Andrew" && x.LastName == "Fuller")
    .NavigateTo(x.Orders)
    .FindEntriesAsync();
Assert.NotEmpty(orders);
</pre>
Request URI: **GET Orders?$filter=Employee/FirstName+eq+%27Andrew%27 and Employee/LastName+eq+%27Fuller%27**
***
### Find all orders for a customer identified by key
_Untyped syntax_
<pre>
var orders = await client
    .For("Customer")
    .Key("ALFKI")
    .NavigateTo("Orders")
    .FindEntriesAsync();
Assert.NotEmpty(orders);
</pre>
_Typed syntax_
<pre>
var orders = await client
    .For&lt;Customers&gt;()
    .Key("ALFKI")
    .NavigateTo&lt;Orders&gt;()
    .FindEntriesAsync();
Assert.NotEmpty(orders);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var orders = await client
    .For(x.Customers)
    .Key("ALFKI")
    .NavigateTo(x.Orders)
    .FindEntriesAsync();
Assert.NotEmpty(orders);
</pre>
Request URI: **GET Customers('ALFKI')/Orders**
***
### Find all order details for an order identified by key
_Untyped syntax_
<pre>
var orderDetails = await client
    .For("Orders")
    .Key(10952)
    .NavigateTo("OrderDetails")
    .FindEntriesAsync();
Assert.NotEmpty(orderDetails);
</pre>
_Typed syntax_
<pre>
var orderDetails = await client
    .For&lt;Orders&gt;()
    .Key(10952)
    .NavigateTo&lt;OrderDetails&gt;()
    .FindEntriesAsync();
Assert.NotEmpty(orderDetails);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var orderDetails = await client
    .For(x.Orders)
    .Key(10952)
    .NavigateTo(x.OrderDetails)
    .FindEntriesAsync();
Assert.NotEmpty(orderDetails);
</pre>
Request URI: **GET Orders(10952)/OrderDetails**
***
### Find all employee's subordinates
_Untyped syntax_
<pre>
var subordinates = await client
    .For("Employees")
    .Key(2)
    .NavigateTo("Subordinates")
    .FindEntriesAsync();
Assert.NotEmpty(subordinates);
</pre>
_Typed syntax_
<pre>
var subordinates = await client
    .For&lt;Employees&gt;()
    .Key(2)
    .NavigateTo(x =&gt; x.Subordinates)
    .FindEntriesAsync();
Assert.NotEmpty(subordinates);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var subordinates = await client
    .For(x.Employees)
    .Key(2)
    .NavigateTo(x.Subordinates)
    .FindEntriesAsync();
Assert.NotEmpty(subordinates);
</pre>
Request URI: **GET Employees(1)/Subordinates**
***
### Find a superior for an employee identified by key
_Untyped syntax_
<pre>
var superior = await client
    .For("Employees")
    .Key(1)
    .NavigateTo("Superior")
    .FindEntryAsync();
Assert.NotNull(superior);
</pre>
_Typed syntax_
<pre>
var superior = await client
    .For&lt;Employees&gt;()
    .Key(1)
    .NavigateTo(x =&gt; x.Superior)
    .FindEntryAsync();
Assert.NotNull(superior);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var superior = await client
    .For(x.Employees)
    .Key(1)
    .NavigateTo(x.Superior)
    .FindEntryAsync();
Assert.NotNull(superior);
</pre>
Request URI: **GET Employees(1)/Superior**
***
### Find a superior for an employee identified by EmployeeID
_Untyped syntax_
<pre>
var superior = await client
    .For("Employees")
    .Filter("EmployeeID+eq+1")
    .NavigateTo("Superior")
    .FindEntryAsync();
Assert.Equal(2, superior.EmployeeID);
</pre>
_Typed syntax_
<pre>
var superior = await client
    .For&lt;Employees&gt;()
    .Filter(x =&gt; x.EmployeeID == 1)
    .NavigateTo(x =&gt; x.Superior)
    .FindEntryAsync();
Assert.Equal(2, superior.EmployeeID);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var superior = await client
    .For(x.Employees)
    .Filter(x.EmployeeID == 1)
    .NavigateTo(x.Superior)
    .FindEntryAsync();
Assert.Equal(2, superior.EmployeeID);
</pre>
Request URI: **GET Employees(1)/Superior**
***
See also:  
[[Expanding results with linked entries]]  
[[Retrieving data]]  