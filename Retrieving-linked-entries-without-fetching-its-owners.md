In addition to expanding results with associated data it's possible to navigate to linked entries directly, without fetching it's relationship principle. The relationship must be defined in OData service schema.
***
### Find all products associated with a category with the given name
<pre>
var x = ODataFilter.Expression;
var products = client
    .From("Categories")
    .Filter(x.CategoryName == "Beverages")
    .NavigateTo("Products")
    .FindEntries();
Assert.NotEmpty(products);
</pre>
Request URI: **GET Products?$filter=Category%2fCategoryName+eq+%27Beverages%27**
***
### Find all employees for a superior with ghe given name
<pre>
var x = ODataFilter.Expression;
var employees = client
    .From("Employees")
    .NavigateTo("Superior")
    .Filter(x.FirstName == "Andrew" && x.LastName == "Fuller")
    .FindEntries();
Assert.NotEmpty(employees);
</pre>
Request URI: **GET Employees?$filter=Superior/FirstName+eq+%27Nancy%27 and Superior/LastName+eq+%27Davolio%27**
***
### Find all orders for an employee with the given name
<pre>
var x = ODataFilter.Expression;
var orders = client
    .From("Orders")
    .NavigateTo("Employees")
    .Filter(x.FirstName == "Andrew" && x.LastName == "Fuller")
    .FindEntries();
Assert.NotEmpty(orders);
</pre>
Request URI: **GET Orders?$filter=Employee/FirstName+eq+%27Andrew%27 and Employee/LastName+eq+%27Fuller%27**
***
### Find all orders for a customer identified by key
<pre>
var orders = client
    .From("Customer")
    .Key("ALFKI")
    .NavigateTo("Orders")
    .FindEntries();
Assert.NotEmpty(orders);
</pre>
Request URI: **GET Customers('ALFKI')/Orders**
***
### Find all order details for an order identified by key
<pre>
var orderDetails = client
    .From("Orders")
    .Key(10952)
    .NavigateTo("OrderDetails")
    .FindEntries();
Assert.NotEmpty(orderDetails);
</pre>
Request URI: **GET Orders(10952)/OrderDetails**
***
### Find all employee's subordinates
<pre>
var subordinates = client
    .From("Employees")
    .Key(2)
    .NavigateTo("Subordinates")
    .FindEntries();
Assert.NotEmpty(subordinates);
</pre>
Request URI: **GET Employees(1)/Subordinates**
***
### Find a superior for an employee identified by key
<pre>
var superior = client
    .From("Employees")
    .Key(1)
    .NavigateTo("Superior")
    .FindEntry();
Assert.NotNull(superior);
</pre>
Request URI: **GET Employees(1)/Superior**
***
### Find a superior for an employee identified by EmployeeID
<pre>
var x = ODataFilter.Expression;
var superior = client
    .From("Employees")
    .Filter(x.EmployeeID == 1)
    .NavigateTo("Superior")
    .FindEntry();
Assert.Equal(2, superior.EmployeeID);
</pre>
Request URI: **GET Employees(1)/Superior**
***
See also:  
[[Expanding results with linked entries]]  
[[Retrieving data]]  