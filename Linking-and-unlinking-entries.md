### Link a product to a category  
_Untyped syntax_
<pre>
var category = await client
    .For("Categories")
    .Set(new { CategoryName = "Test1" })
    .InsertEntryAsync();
var product = await client
    .For("Products")
    .Set(new { ProductName = "Test2" })
    .InsertEntryAsync();

await client
    .For("Products")
    .Key(product)
    .LinkEntryAsync("Category", category);
</pre>
_Typed syntax_
<pre>
var category = await client
    .For&lt;Categories&gt;()
    .Set(new { CategoryName = "Test1" })
    .InsertEntryAsync();
var product = await client
    .For&lt;Products&gt;()
    .Set(new { ProductName = "Test2" })
    .InsertEntryAsync();

await client
    .For&lt;Products&gt;()
    .Key(product)
    .LinkEntryAsync(x =&gt; x.Category, category);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var category = await client
    .For(x.Categories)
    .Set(x.CategoryName = "Test1")
    .InsertEntryAsync();
var product = await client
    .For(x.Products)
    .Set(x.ProductName = "Test2")
    .InsertEntryAsync();

await client
    .For(x.Products)
    .Key(product)
    .LinkEntry(x.Category, category);
</pre>
Request URI: **PUT Products(79)/$links/Category**  
Request content:  
<pre>
&lt;uri xmlns=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/metadata&quot;&gt;Categories(10)&lt;/uri&gt;
</pre>
***
### Link a product to a different category  
_Untyped syntax_
<pre>
var category = await client
    .For("Categories")
    .Set(new { CategoryName = "Test1" })
    .InsertEntryAsync();
var product = await client
    .For("Products")
    .Set(new { ProductName = "Test2", CategoryID = 1 })
    .InsertEntryAsync();

await client
    .For("Products")
    .Key(product)
    .LinkEntryAsync("Category", category);
</pre>
_Typed syntax_
<pre>
var category = await client
    .For&lt;Categories&gt;()
    .Set(new { CategoryName = "Test1" })
    .InsertEntryAsync();
var product = await client
    .For&lt;Products&gt;()
    .Set(new { ProductName = "Test2", CategoryID = 1 })
    .InsertEntryAsync();

await client
    .For&lt;Products&gt;()
    .Key(product)
    .LinkEntryAsync(x =&gt; x.Category, category);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var category = await client
    .For(x.Categories)
    .Set(x.CategoryName = "Test1")
    .InsertEntryAsync();
var product = await client
    .For(x.Products)
    .Set(x.ProductName = "Test2", x.CategoryID = 1)
    .InsertEntryAsync();

await client
    .For(x.Products)
    .Key(product)
    .LinkEntryAsync(x.Category, category);
</pre>
Request URI: **PUT Products(80)/$links/Category**  
Request content:  
<pre>
&lt;uri xmlns=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/metadata&quot;&gt;Categories(11)&lt;/uri&gt;
</pre>
***
### Unlink a product from a category  
_Untyped syntax_
<pre>
var category = await client
    .For("Categories")
    .Set(new { CategoryName = "Test6" })
    .InsertEntryAsync();
var product = await client
    .For("Products")
    .Set(new { ProductName = "Test7", Category = category })
    .InsertEntryAsync();

await client
    .For("Products")
    .Key(product)
    .UnlinkEntryAsync("Category");
</pre>
_Typed syntax_
<pre>
var category = await client
    .For&lt;Categories&gt;()
    .Set(new { CategoryName = "Test6" })
    .InsertEntryAsync();
var product = await client
    .For&lt;Products&gt;()
    .Set(new { ProductName = "Test7", Category = category })
    .InsertEntryAsync();

await client
    .For&lt;Products&gt;()
    .Key(product)
    .UnlinkEntryAsync(x =&gt; x.Category);
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var category = await client
    .For(x.Categories)
    .Set(x.CategoryName = "Test6")
    .InsertEntryAsync();
var product = await client
    .For(x.Products)
    .Set(x.ProductName = "Test7", x.Category = category)
    .InsertEntryAsync();

await client
    .For(x.Products)
    .Key(product)
    .UnlinkEntryAsync(x.Category);
</pre>
Request URI: **DELETE Products(81)/$links/Category**  
***
### Link a category to multiple products    
_Untyped syntax_
<pre>
var category = await client
    .For("Categories")
    .Set(new { CategoryName = "Test3" })
    .InsertEntryAsync();
var product1 = await client
    .For("Products")
    .Set(new { ProductName = "Test4", UnitPrice = 21m, CategoryID = 1 })
    .InsertEntryAsync();
var product2 = await client
    .For("Products")
    .Set(new { ProductName = "Test5", UnitPrice = 22m, CategoryID = 1 })
    .InsertEntryAsync();

await client
    .For("Categories")
    .Key(category)
    .LinkEntryAsync("Products", new[] { product1, product2 });
</pre>
_Typed syntax_
<pre>
var category = await client
    .For&lt;Categories&gt;()
    .Set(new { CategoryName = "Test3" })
    .InsertEntryAsync();
var product1 = await client
    .For&lt;Products&gt;()
    .Set(new { ProductName = "Test4", UnitPrice = 21m, CategoryID = 1 })
    .InsertEntryAsync();
var product2 = await client
    .For&lt;Products&gt;()
    .Set(new { ProductName = "Test5", UnitPrice = 22m, CategoryID = 1 })
    .InsertEntryAsync();

await client
    .For&lt;Categories&gt;()
    .Key(category)
    .LinkEntryasync(x =&gt; x.Products, new[] { product1, product2 });
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
var category = await client
    .For(x.Categories)
    .Set(x.CategoryName = "Test3")
    .InsertEntryAsync();
var product1 = await client
    .For(x.Products)
    .Set(x.ProductName = "Test4", x.UnitPrice = 21m, x.CategoryID = 1)
    .InsertEntryAsync();
var product2 = await client
    .For("Products")
    .Set(x.ProductName = "Test5", x.UnitPrice = 22m, x.CategoryID = 1)
    .InsertEntryAsync();

await client
    .For("Categories")
    .Key(category)
    .LinkEntryAsync(x.Products, new[] { product1, product2 });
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
