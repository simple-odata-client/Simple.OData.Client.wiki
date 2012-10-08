Simple.Data method **Insert** is used to create new entries in OData collections.
***
### Insert an entry by specifying all it's fields
<pre>
var product = _db.Products.Insert(ProductName: "Test1", UnitPrice: 18m);
Assert.Equal("Test1", product.ProductName);
</pre>
Request URI: **Products**  
Request content:
<pre>
&lt;entry xmlns:d=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices&quot; xmlns:m=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/metadata&quot; xmlns=&quot;http://www.w3.org/2005/Atom&quot;&gt;
  &lt;title /&gt;
  &lt;updated&gt;2012-10-08T14:02:51.8990000Z&lt;/updated&gt;
  &lt;author&gt;
    &lt;name /&gt;
  &lt;/author&gt;
  &lt;id /&gt;
  &lt;content type=&quot;application/xml&quot;&gt;
    &lt;m:properties&gt;
      &lt;d:ProductName&gt;Test1&lt;/d:ProductName&gt;
      &lt;d:UnitPrice m:type=&quot;Edm.Decimal&quot;&gt;18&lt;/d:UnitPrice&gt;
    &lt;/m:properties&gt;
  &lt;/content&gt;
&lt;/entry&gt;
</pre>
***
See also:  
[[Modifying data]]  
Simple.Data documentation for [Insert](http://simplefx.org/simpledata/docs/pages/Modify/AddingData.html)