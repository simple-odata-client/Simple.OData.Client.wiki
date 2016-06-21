Using **Expand** clause it's possible to expand results with associated data. Expanded entries must be defined as relationships in OData service schema.
***
### Find a category by name, expand with associated products
_Untyped syntax_
<pre>
var category = await client
    .For("Categories")
    .Filter("CategoryName+eq+%27Beverages%27")
    .Expand("Products")
    .FindEntryAsync();
Assert.Equal("Beverages", category["CategoryName"]);
Assert.True((category.Products as IEnumerable&lt;object&gt;).Count() &gt; 0);
</pre>
_Typed syntax_
<pre>
var category = await client
    .For&lt;Categories&gt;()
    .Filter(x =&gt; x.CategoryName == "Beverages")
    .Expand(x =&gt; x.Products)
    .FindEntryAsync();
Assert.Equal("Beverages", category.CategoryName);
Assert.True(category.Products.Count() &gt; 0);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var category = await client
    .For(x.Categories)
    .Filter(x.CategoryName == "Beverages")
    .Expand(x.Products)
    .FindEntryAsync();
Assert.Equal("Beverages", category.CategoryName);
Assert.True((category.Products as IEnumerable&lt;object&gt;).Count() &gt; 0);
</pre>
Request URI: **GET Categories?$filter=CategoryName+eq+%27Beverages%27&$expand=Products&$top=1**
***
### Find all categories expanded with associated products (one-to-many relationship expansion)
_Untyped syntax_
<pre>
var categories = await client
    .For("Categories")
    .Expand("Products")
    .FindEntriesAsync();
Assert.True(categories.Count &gt; 0);
Assert.True((categories[0]["Products"] as IEnumerable&lt;object&gt;).Count() &gt; 0);
</pre>
_Typed syntax_
<pre>
var categories = await client
    .For&lt;Categories&gt;()
    .Expand&lt;Products&gt;()
    .FindEntriesAsync();
Assert.True(categories.Count() &gt; 0);
Assert.True(categories.First().Products.Count() &gt; 0);
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
IEnumerable&lt;dynamic&gt; categories = await client
    .For(x.Categories)
    .Expand(x.Products)
    .FindEntriesAsync();
Assert.True(categories.Count() &gt; 0);
Assert.True((categories.First().Products as IEnumerable&lt;object&gt;).Count() &gt; 0);
</pre>
Request URI: **GET Categories?expand=Products**
***
### Find all products expanded with linked categories (many-to-one relationship expansion)
_Untyped syntax_
<pre>
var products = await client
    .For("Products")
    .Expand("Category")
    .FindEntriesAsync();
Assert.True(products.Count &gt; 0);
Assert.Equal("Beverages", (products[0]["Category"] as IDictionary&lt;string, object&gt;)["CategoryName"]);
</pre>
_Typed syntax_
<pre>
var products = awaitclient
    .For&lt;Products&gt;()
    .Expand(x =&gt; x.Category)
    .FindEntriesAsync();
Assert.True(products.Count() &gt; 0);
Assert.Equal("Beverages", products.First().Category.CategoryName);
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
IEnumerable&lt;dynamic&gt; products = await client
    .For(x.Products)
    .Expand(x.Category)
    .FindEntriesAsync();
Assert.True(products.Count() &gt; 0);
Assert.Equal("Beverages", products.First().Category.CategoryName);
</pre>
Request URI: **GET Products?$expand=Category**
***
### Get a customer by key, expand with associated orders
_Untyped syntax_
<pre>
var customer = await client
    .For("Customers")
    .Key("ALFKI")
    .Expand("Orders")
    .FindEntryAsync();
Assert.Equal("ALFKI", customer["CustomerID"]);
Assert.True(customer.Orders.Count &gt; 0);
</pre>
_Typed syntax_
<pre>
var customer = await client
    .For&lt;Customers&gt;()
    .Key("ALFKI")
    .Expand&lt;Orders&gt;()
    .FindEntryAsync();
Assert.Equal("ALFKI", customer.CustomerID);
Assert.True(customer.Orders.Count() &gt; 0);
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
var customer = await client
    .For(x.Customers)
    .Key("ALFKI")
    .Expand(x.Orders)
    .FindEntryAsync();
Assert.Equal("ALFKI", customer.CustomerID);
Assert.True((customer.Orders as IEnumerable&ltobject&gt;).Count() &gt; 0);
</pre>
Request URI: **GET Customers(%27ALFKI%27)?$expand=Orders**
***
### Find all employees, expand with associated subordinates
_Untyped syntax_
<pre>
var employees = await client
    .For("Employees")
    .Expand("Subordinates")
    .FindEntriesAsync();
Assert.True(employees.Count > 0);
Assert.True((employees[0]["Subordinates"] as IEnumerable&lt;object&gt;).Count() == 0);
Assert.True((employees[0]["Subordinates"] as IEnumerable&lt;object&gt;).Count() &gt; 0);
</pre>
_Typed syntax_
<pre>
var employees = await client
    .For&lt;Employees&gt;()
    .Expand(x =&gt; x.Subordinates)
    .FindEntriesAsync();
Assert.True(employees.Count() > 0);
Assert.True(employees.First().Subordinates.Count() == 0);
Assert.True(employees.First().Subordinates.Count() &gt; 0);
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
IEnumerable&lt;dynamic&gt; employees = await client
    .For(x.Employees)
    .Expand(x.Subordinates)
    .FindEntriesAsync();
Assert.True(employees.Count > 0);
Assert.True((employees.First().Subordinates as IEnumerable&lt;object&gt;).Count() == 0);
Assert.True((employees.First().Subordinates as IEnumerable&lt;object&gt;).Count() &gt; 0);
</pre>
Request URI: **GET Employees?$expand=Subordinates**
***
### Find an employee with it's superior
_Untyped syntax_
<pre>
var employee = await client
    .For("Employees")
    .Filter("(FirstName+eq+%27Nancy%27+and+LastName+eq+%27Davolio%27)")
    .Expand("Superior")
    .FindEntriesAsync();
Assert.NotNull(employee);
Assert.NotNull(employee["Superior"]);
</pre>
_Typed syntax_
<pre>
var employee = await client
    .For&lt;Employees&gt;()
    .Filter(x =&gt; x.FirstName == "Nancy" && x.LastName == "Davolio")
    .Expand(x =&gt; x.Superior)
    .FindEntriesAsync();
Assert.NotNull(employee);
Assert.NotNull(employee.Superior);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var employee = await client
    .For(x.Employees)
    .Filter(x.FirstName == "Nancy" && x.LastName == "Davolio")
    .Expand(x.Superior)
    .FindEntriesAsync();
Assert.NotNull(employee);
Assert.NotNull(employee.Superior);
</pre>
Request URI: **GET Employees?$filter=(FirstName+eq+%27Nancy%27+and+LastName+eq+%27Davolio%27)&$expand=Superior&$top=1**
***
See also:  
[[Retrieving linked entries without fetching its owners]]  
[[Retrieving data]]  