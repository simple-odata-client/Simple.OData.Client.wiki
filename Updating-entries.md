OData supports updates only by resource key, so in case the entry is identified by non-key properties or multiple entries should be updated, corresponding entry keys should first be retrieved on a client side and only then Update request can be invoked for each key value. Simple.OData.Client simplifies non-key and multiple entry updates by supporting passing an OData filter expression to an update operation. Bear in mind however that filter-based updates will typicall result in execution of multiple OData requests.

OData adapter tries to optimize request payload and wherever possible sends MERGE command with only the changed data instead of PUT with the whole entry content.
***
### Update a product by key
_Untyped syntax_
<pre>
client
    .For("Products")
    .Key(1)
    .Set(new
    { 
        UnitPrice = 123m,
    })
    .UpdateEntry();
</pre>
_Typed syntax_
<pre>
client
    .For&lt;Products&gt;()
    .Key(1)
    .Set(new
    { 
        UnitPrice = 123m,
    })
    .UpdateEntry();
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
client
    .For(x.Products)
    .Key(1)
    .Set(
        x.UnitPrice = 123m
    )
    .UpdateEntry();
</pre>
Request URI: **GET Products?$filter=ProductName+eq+%27Chai%27**  
Request URI: **MERGE Products(1)**  
Request content:  
<pre>
&lt;entry xmlns:d=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices&quot; xmlns:m=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/metadata&quot; xmlns=&quot;http://www.w3.org/2005/Atom&quot;&gt;
  &lt;title /&gt;
  &lt;updated&gt;2012-10-09T12:58:16.7080000Z&lt;/updated&gt;
  &lt;author&gt;
    &lt;name /&gt;
  &lt;/author&gt;
  &lt;id /&gt;
  &lt;content type=&quot;application/xml&quot;&gt;
    &lt;m:properties&gt;
      &lt;d:UnitPrice m:type=&quot;Edm.Decimal&quot;&gt;123&lt;/d:UnitPrice&gt;
    &lt;/m:properties&gt;
  &lt;/content&gt;
&lt;/entry&gt;
</pre>
***
### Update multiple products
_Untyped syntax_
<pre>
client
    .For("Products")
    .Filter("length(ProductName)+eq+4")
    .Set(new
    { 
        UnitPrice = 123m,
    })
    .UpdateEntry();
</pre>
_Untyped syntax_
<pre>
client
    .For&lt;Products&gt;()
    .Filter(x =&gt; x.ProductName.Length() == 4)
    .Set(new
    { 
        UnitPrice = 123m,
    })
    .UpdateEntry();
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
client
    .For(x.Products)
    .Filter(x.ProductName.Length() == 4)
    .Set(
        x.UnitPrice = 123m,
    )
    .UpdateEntry();
</pre>
Request URI: **N/A** (separate PUT/MERGE request for each entry matching search criteria)  
***
See also:  
[[Updating entries with links]]  
[[Modifying data]]  
