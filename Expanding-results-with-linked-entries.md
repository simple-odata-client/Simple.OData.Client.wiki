Using **Expand** clause it's possible to expand results with associated data. Expanded entries must be defined as relationships in OData service schema.
***
### Find a category by name, expand with associated products
_Untyped syntax_
<pre>
var category = client
    .For("Categories")
    .Filter("CategoryName+eq+%27Beverages%27")
    .Expand("Products")
    .FindEntry();
Assert.Equal("Beverages", category["CategoryName"]);
Assert.True((category.Products as IEnumerable&lt;object&gt;).Count() &gt; 0);
</pre>
_Typed syntax_
<pre>
var category = client
    .For&lt;Categories&gt;()
    .Filter(x =&gt; x.CategoryName == "Beverages")
    .Expand&lt;Products&gt;()
    .FindEntry();
Assert.Equal("Beverages", category.CategoryName);
Assert.True(category.Products.Count() &gt; 0);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var category = client
    .For(x.Categories)
    .Filter(x.CategoryName == "Beverages")
    .Expand(x.Products)
    .FindEntry();
Assert.Equal("Beverages", category.CategoryName);
Assert.True((category.Products as IEnumerable&lt;object&gt;).Count() &gt; 0);
</pre>
Request URI: **GET Categories?$filter=CategoryName+eq+%27Beverages%27&$expand=Products&$top=1**
***
### Find all categories expanded with associated products (one-to-many relationship expansion)
_Untyped syntax_
<pre>
var categories = client
    .For("Categories")
    .Expand("Products")
    .FindEntries();
Assert.True(categories.Count &gt; 0);
Assert.True((categories[0]["Products"] as IEnumerable&lt;object&gt;).Count() &gt; 0);
</pre>
_Typed syntax_
<pre>
var categories = client
    .For&lt;Categories&gt;()
    .Expand&lt;Products&gt;()
    .FindEntries();
Assert.True(categories.Count() &gt; 0);
Assert.True(categories.First().Products.Count() &gt; 0);
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
IEnumerable&lt;dynamic&gt; categories = client
    .For(x.Categories)
    .Expand(x.Products)
    .FindEntries();
Assert.True(categories.Count() &gt; 0);
Assert.True((categories.First().Products as IEnumerable&lt;object&gt;).Count() &gt; 0);
</pre>
Request URI: **GET Categories?expand=Products**
***
### Find all products expanded with linked categories (many-to-one relationship expansion)
_Untyped syntax_
<pre>
var products = client
    .For("Products")
    .Expand("Category")
    .FindEntries();
Assert.True(products.Count &gt; 0);
Assert.Equal("Beverages", (products[0]["Category"] as IDictionary&lt;string, object&gt;)["CategoryName"]);
</pre>
_Typed syntax_
<pre>
var products = client
    .For&lt;Products&gt;()
    .Expand(x =&gt; x.Category)
    .FindEntries();
Assert.True(products.Count() &gt; 0);
Assert.Equal("Beverages", products.First().Category.CategoryName);
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
IEnumerable&lt;dynamic&gt; products = client
    .For(x.Products)
    .Expand(x.Category)
    .FindEntries();
Assert.True(products.Count() &gt; 0);
Assert.Equal("Beverages", products.First().Category.CategoryName);
</pre>
Request URI: **GET Products?$expand=Category**
***
### Get a customer by key, expand with associated orders
_Untyped syntax_
<pre>
var customer = client
    .For("Customers")
    .Get("ALFKI")
    .Expand("Orders")
    .FindEntry();
Assert.Equal("ALFKI", customer["CustomerID"]);
Assert.True(customer.Orders.Count &gt; 0);
</pre>
_Typed syntax_
<pre>
var customer = client
    .For&lt;Customers&gt;()
    .Get("ALFKI")
    .Expand&lt;Orders&gt;()
    .FindEntry();
Assert.Equal("ALFKI", customer.CustomerID);
Assert.True(customer.Orders.Count() &gt; 0);
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
var customer = client
    .For(x.Customers)
    .Get("ALFKI")
    .Expand(x.Orders)
    .FindEntry();
Assert.Equal("ALFKI", customer.CustomerID);
Assert.True((customer.Orders as IEnumerable&ltobject&gt;).Count() &gt; 0);
</pre>
Request URI: **GET Customers(%27ALFKI%27)?$expand=Orders**
***
### Find all employees, expand with associated subordinates
_Untyped syntax_
<pre>
var employees = client
    .For("Employees")
    .Expand("Subordinates")
    .FindEntries();
Assert.True(employees.Count > 0);
Assert.True((employees[0]["Subordinates"] as IEnumerable&lt;object&gt;).Count() == 0);
Assert.True((employees[0]["Subordinates"] as IEnumerable&lt;object&gt;).Count() &gt; 0);
</pre>
_Typed syntax_
<pre>
var employees = client
    .For&lt;Employees&gt;()
    .Expand(x =&gt; x.Subordinates)
    .FindEntries();
Assert.True(employees.Count() > 0);
Assert.True(employees.First().Subordinates.Count() == 0);
Assert.True(employees.First().Subordinates.Count() &gt; 0);
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
IEnumerable&lt;dynamic&gt; employees = client
    .For(x.Employees)
    .Expand(x.Subordinates)
    .FindEntries();
Assert.True(employees.Count > 0);
Assert.True((employees.First().Subordinates as IEnumerable&lt;object&gt;).Count() == 0);
Assert.True((employees.First().Subordinates as IEnumerable&lt;object&gt;).Count() &gt; 0);
</pre>
Request URI: **GET Employees?$expand=Subordinates**
***
### Find an employee with it's superior
_Untyped syntax_
<pre>
var employee = client
    .For("Employees")
    .Filter("(FirstName+eq+%27Nancy%27+and+LastName+eq+%27Davolio%27)")
    .Expand("Superior")
    .FindEntries();
Assert.NotNull(employee);
Assert.NotNull(employee["Superior"]);
</pre>
_Typed syntax_
<pre>
var employee = client
    .For&lt;Employees&gt;()
    .Filter(x =&gt; x.FirstName == "Nancy" && x.LastName == "Davolio")
    .Expand(x =&gt; x.Superior)
    .FindEntries();
Assert.NotNull(employee);
Assert.NotNull(employee.Superior);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var employee = client
    .For(x.Employees)
    .Filter(x.FirstName == "Nancy" && x.LastName == "Davolio")
    .Expand(x.Superior)
    .FindEntries();
Assert.NotNull(employee);
Assert.NotNull(employee.Superior);
</pre>
Request URI: **GET Employees?$filter=(FirstName+eq+%27Nancy%27+and+LastName+eq+%27Davolio%27)&$expand=Superior&$top=1**
***
See also:  
[[Retrieving linked entries without fetching its owners]]  
[[Retrieving data]]  