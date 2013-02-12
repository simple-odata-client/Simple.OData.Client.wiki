### Link a product to a category  
<pre>
var category = client
    .For("Categories")
    .Set(new { CategoryName = "Test1" })
    .InsertEntry();
var product = client
    .For("Products")
    .Set(new { ProductName = "Test2" })
    .InsertEntry();

client
    .For("Products")
    .Key(product)
    .LinkEntry("Category", category);
</pre>
Request URI: **PUT Products(79)/$links/Category**  
Request content:  
<pre>
&lt;uri xmlns=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/metadata&quot;&gt;Categories(10)&lt;/uri&gt;
</pre>
***
### Link a product to a different category  
<pre>
var category = client
    .For("Categories")
    .Set(new { CategoryName = "Test1" })
    .InsertEntry();
var product = client
    .For("Products")
    .Set(new { ProductName = "Test2", CategoryID = 1 })
    .InsertEntry();

client
    .For("Products")
    .Key(product)
    .LinkEntry("Category", category);
</pre>
Request URI: **PUT Products(80)/$links/Category**  
Request content:  
<pre>
&lt;uri xmlns=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/metadata&quot;&gt;Categories(11)&lt;/uri&gt;
</pre>
***
### Unlink a product from a category  
<pre>
var category = client
    .For("Categories")
    .Set(new { CategoryName = "Test6" })
    .InsertEntry();
var product = client
    .For("Products")
    .Set(new { ProductName = "Test7", Category = category })
    .InsertEntry();

client
    .For("Products")
    .Key(product)
    .UnlinkEntry("Category");
</pre>
Request URI: **DELETE Products(81)/$links/Category**  
***
### Link a category to multiple products    
<pre>
var category = client
    .For("Categories")
    .Set(new { CategoryName = "Test3" })
    .InsertEntry();
var product1 = client
    .For("Products")
    .Set(new { ProductName = "Test4", UnitPrice = 21m, CategoryID = 1 })
    .InsertEntry();
var product2 = client
    .For("Products")
    .Set(new { ProductName = "Test5", UnitPrice = 22m, CategoryID = 1 })
    .InsertEntry();

client
    .For("Categories")
    .Key(category)
    .LinkEntry("Products", new[] { product1, product2 });
</pre>
Request URI: **MERGE Categories(13)/$links/Products**  
Request content:
<pre>
&lt;entry xmlns:d=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices&quot; xmlns:m=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/metadata&quot; xmlns=&quot;http://www.w3.org/2005/Atom&quot;&gt;
  &lt;title /&gt;
  &lt;updated&gt;2012-10-15T14:45:21.7200000Z&lt;/updated&gt;
  &lt;author&gt;
    &lt;name /&gt;
  &lt;/author&gt;
  &lt;id /&gt;
  &lt;content type=&quot;application/xml&quot;&gt;
    &lt;m:properties /&gt;
  &lt;/content&gt;
  &lt;link rel=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/related/Products&quot; type=&quot;application/atom+xml;type=Entry&quot; title=&quot;Products&quot; href=&quot;Products(110)&quot; /&gt;
  &lt;link rel=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/related/Products&quot; type=&quot;application/atom+xml;type=Entry&quot; title=&quot;Products&quot; href=&quot;Products(111)&quot; /&gt;
&lt;/entry&gt;
</pre>
***
See also:  
[[Adding entries with links]]  
[[Updating entries with links]]  
[[Modifying data]]  
