Simple.Data method **Update** is used to create new entries in OData collections.

OData supports updates only by resource key, so in case the entry is identified by non-key properties, the adapter first issue HTTP GET request to retrieve entry's key value and then invokes HTTP DELETE request with the key value.
***
### Update single field by product name
<pre>
_db.Products.UpdateByProductName(ProductName: "Chai", UnitPrice: 123m);
var product = _db.Products.FindByProductName("Chai");
Assert.Equal(123m, product.UnitPrice);
</pre>
Request URI: **MERGE Products(1)**  
Request content:  
<pre>
MERGE http://nrkdt58341/Temporary_Listen_Addresses/SimpleODataTestService2/Products(1) HTTP/1.1
Content-Type: application/atom+xml;type=entry
Host: nrkdt58341
Content-Length: 453
Expect: 100-continue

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
See also:  
[[Modifying data]]  
Simple.Data documentation for [Update](http://simplefx.org/simpledata/docs/pages/Modify/UpdatingData.html)