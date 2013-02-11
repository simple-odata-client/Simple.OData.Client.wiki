### Insert a product with associated category specified by CategoryID
<pre>
using Entry = System.Collections.Generic.Dictionary&lt;string, object&gt;;
var category = client
    .From("Categories")
    .InsertEntry(new Entry() 
    { 
        { "CategoryName", "Test3" }, 
    }, true);
var product = client.InsertEntry("Products", new Entry() 
    { 
        { "ProductName", "Test4" }, 
        { "UnitPrice", 18m },
        { "CategoryID", category["CategoryID] },
    }, true);
Assert.Equal("Test4", product["ProductName"]);
Assert.Equal(category["CategoryID"], product["CategoryID"]);
</pre>
Request URI: **POST Products**  
Request content:
<pre>
&lt;entry xmlns:d=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices&quot; xmlns:m=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/metadata&quot; xmlns=&quot;http://www.w3.org/2005/Atom&quot;&gt;
  &lt;title /&gt;
  &lt;updated&gt;2012-10-08T14:41:14.7420000Z&lt;/updated&gt;
  &lt;author&gt;
    &lt;name /&gt;
  &lt;/author&gt;
  &lt;id /&gt;
  &lt;content type=&quot;application/xml&quot;&gt;
    &lt;m:properties&gt;
      &lt;d:ProductName&gt;Test4&lt;/d:ProductName&gt;
      &lt;d:UnitPrice m:type=&quot;Edm.Decimal&quot;&gt;18&lt;/d:UnitPrice&gt;
      &lt;d:CategoryID m:type=&quot;Edm.Int32&quot;&gt;10&lt;/d:CategoryID&gt;
    &lt;/m:properties&gt;
  &lt;/content&gt;
&lt;/entry&gt;
</pre>
***

### Insert a product with associated category specified by category object
<pre>
using Entry = System.Collections.Generic.Dictionary&lt;string, object&gt;;
var category = client
    .From("Categories")
    .InsertEntry(new Entry() 
    { 
        { "CategoryName", "Test5" }, 
    }, true);
var product = client.InsertEntry("Products", new Entry() 
    { 
        { "ProductName", "Test6" }, 
        { "UnitPrice", 18m },
        { "Category", category },
    }, true);
Assert.Equal("Test6", product["ProductName"]);
Assert.Equal(category.CategoryID, product.CategoryID);
</pre>
Request URI: **POST Products**  
Request content:
<pre>
&lt;entry xmlns:d=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices&quot; xmlns:m=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/metadata&quot; xmlns=&quot;http://www.w3.org/2005/Atom&quot;&gt;
  &lt;title /&gt;
  &lt;updated&gt;2012-10-08T14:43:54.5200000Z&lt;/updated&gt;
  &lt;author&gt;
    &lt;name /&gt;
  &lt;/author&gt;
  &lt;id /&gt;
  &lt;content type=&quot;application/xml&quot;&gt;
    &lt;m:properties&gt;
      &lt;d:ProductName&gt;Test6&lt;/d:ProductName&gt;
      &lt;d:UnitPrice m:type=&quot;Edm.Decimal&quot;&gt;18&lt;/d:UnitPrice&gt;
    &lt;/m:properties&gt;
  &lt;/content&gt;
  &lt;link rel=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/related/Category&quot; type=&quot;application/atom+xml;type=Entry&quot; title=&quot;Category&quot; href=&quot;Categories(11)&quot; /&gt;
&lt;/entry&gt;
</pre>
***
See also:  
[[Adding entries]]  
[[Linking and unlinking entries]]  
[[Modifying data]]  
