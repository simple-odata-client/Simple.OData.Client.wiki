OData supports updates only by resource key, so in case the entry is identified by non-key properties, the client application should first retrieve entry's key value and only then invoke Update request with the key value.

OData adapter tries to optimize request payload and wherever possible sends MERGE command with only the changed data instead of PUT with the whole entry content.
***
### Update a product by key
<pre>
client
    .From("Products")
    .Key(1)
    .Set(new
    { 
        UnitPrice = 123m,
    }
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
See also:  
[[Updating entries with links]]  
[[Modifying data]]  
