### Update a product and link a category
_Untyped syntax_
<pre>
var category = client
    .For("Categories")
    .Set(new 
    { 
        CategoryName = "Test1",
    })
    .InsertEntry();
var products = client
    .For("Products")
    .Set(new 
    { 
        ProductName = "Test2",
        UnitPrice = 18m,
        CategoryID = 1,
    })
    .InsertEntry();
client
    .For("Products")
    .Key(product)
    .Set(new 
    { 
        UnitPrice = 19m,
        Category = category,
    })
    .UpdateEntry();
</pre>
_Typed syntax_
<pre>
var category = client
    .For&lt;Categories&gt;()
    .Set(new 
    { 
        CategoryName = "Test1",
    })
    .InsertEntry();
var products = client
    .For&lt;Products&gt;()
    .Set(new 
    { 
        ProductName = "Test2",
        UnitPrice = 18m,
        CategoryID = 1,
    })
    .InsertEntry();
client
    .For&lt;Products&gt;()
    .Key(product)
    .Set(new 
    { 
        UnitPrice = 19m,
        Category = category,
    })
    .UpdateEntry();
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
var category = client
    .For(x.Categories)
    .Set(
        x.CategoryName = "Test1",
    )
    .InsertEntry();
var products = client
    .For(x.Products)
    .Set(
        x.ProductName = "Test2",
        x.UnitPrice = 18m,
        x.CategoryID = 1
    )
    .InsertEntry();
client
    .For(x.Products)
    .Key(product)
    .Set(
        x.UnitPrice = 19m,
        x.Category = category,
    );
</pre>
Request URI: **MERGE Products(78)**  
Request content:  
<pre>
&lt;entry xmlns:d=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices&quot; xmlns:m=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/metadata&quot; xmlns=&quot;http://www.w3.org/2005/Atom&quot;&gt;
  &lt;title /&gt;
  &lt;updated&gt;2012-10-09T14:49:36.0090000Z&lt;/updated&gt;
  &lt;author&gt;
    &lt;name /&gt;
  &lt;/author&gt;
  &lt;id /&gt;
  &lt;content type=&quot;application/xml&quot;&gt;
    &lt;m:properties&gt;
      &lt;d:UnitPrice m:type=&quot;Edm.Decimal&quot;&gt;19&lt;/d:UnitPrice&gt;
    &lt;/m:properties&gt;
  &lt;/content&gt;
  &lt;link rel=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/related/Category&quot; type=&quot;application/atom+xml;type=Entry&quot; title=&quot;Category&quot; href=&quot;Categories(9)&quot; /&gt;
&lt;/entry&gt;
</pre>
***
### Update a product and unlink a category  
At the present time OData protocol does not support updating entry properties and clearing it's links in a single HTTP request (it is however possible to set links within a single HTTP request as shown in the first example). But Simple.OData.Client detects this condition and issues two separate requests (POST followed by DELETE).
_Untyped syntax_
<pre>
var products = client
    .For("Products")
    .Set(new
    { 
        ProductName = "Test2",
        UnitPrice = 18m,
        CategoryID = 1,
    })
    .InsertEntry();
client
    .For("Products")
    .Key(product)
    .Set(new 
    { 
        UnitPrice = 19m,
        Category = null,
    })
    .UpdateEntry();
</pre>
_Typed syntax_
<pre>
var products = client
    .For&lt;Products&gt;()
    .Set(new
    { 
        ProductName = "Test2",
        UnitPrice = 18m,
        CategoryID = 1,
    })
    .InsertEntry();
client
    .For&lt;Products&gt;()
    .Key(product)
    .Set(new 
    { 
        UnitPrice = 19m,
        Category = null,
    })
    .UpdateEntry();
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
var products = client
    .For(x.Products)
    .Set(
        x.ProductName = "Test2",
        x.UnitPrice = 18m,
        x.CategoryID = 1,
    )
    .InsertEntry();
client
    .For(x.Products)
    .Key(product)
    .Set(
        x.UnitPrice = 19m,
        x.Category = null,
    )
    .UpdateEntry();
</pre>
Request URI: **MERGE Products(78)**  
Request content:  
<pre>&lt;entry xmlns:d=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices&quot; xmlns:m=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/metadata&quot; xmlns=&quot;http://www.w3.org/2005/Atom&quot;&gt;<br/>  &lt;title /&gt;<br/>  &lt;updated&gt;2012-10-11T17:11:57.3670000Z&lt;/updated&gt;<br/>  &lt;author&gt;<br/>    &lt;name /&gt;<br/>  &lt;/author&gt;<br/>  &lt;id /&gt;<br/>  &lt;content type=&quot;application/xml&quot;&gt;<br/>    &lt;m:properties&gt;<br/>      &lt;d:UnitPrice m:type=&quot;Edm.Decimal&quot;&gt;19&lt;/d:UnitPrice&gt;<br/>    &lt;/m:properties&gt;<br/>  &lt;/content&gt;<br/>&lt;/entry&gt;<br/></pre>
Request URI: **DELETE Products(78)/$links/Category**  
***
See also:  
[[Updating entries]]  
[[Linking and unlinking entries]]  
[[Modifying data]]  
