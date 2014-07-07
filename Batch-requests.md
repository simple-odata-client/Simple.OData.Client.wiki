To optimize network communication OData protocol supports sending multiple updates in batches. This is not the same as wrapping updates in transactions (the underlying OData service provider may not even support transactions, and OData client would be completely unaware of this fact), however it's a very efficient method of sending multiple update requests in a single HTTP POST request. **Simple.OData.Client** has a special class **ODataBatch** to wrap multiple operations in a batch.
***
### Insert a single entry in a batch and complete the batch  
_Untyped syntax_
<pre>
using (var batch = new ODataBatch(serviceUri))
{
    var client = new ODataClient(batch);
    await client
        .For("Products")
        .Set(new  { ProductName = "Test1", UnitPrice = 21m })
        .InsertEntryAsync(false);
    await batch.CompleteAsync();
}
</pre>
_Typed syntax_
<pre>
using (var batch = new ODataBatch(serviceUri))
{
    var client = new ODataClient(batch);
    await client
        .For&lt;Products&gt;()
        .Set(new  { ProductName = "Test1", UnitPrice = 21m })
        .InsertEntryAsync(false);
    await batch.CompleteAsync();
}
</pre>
_Dynamic syntax_
<pre>
var x = ODataFilter.Expression;
using (var batch = new ODataBatch(serviceUri))
{
    var client = new ODataClient(batch);
    await client
        .For(x.Products)
        .Set(x.ProductName = "Test1", x.UnitPrice = 21m)
        .InsertEntryAsync(false);
    await batch.Complete();
}
</pre>
Request URI: **POST /$batch**  
Request content:  
<pre>
--batch_6799b226-8c57-4bd6-b8b0-700f83cd0b71
Content-Type: multipart/mixed; boundary=changeset_2a9a9ccb-5d0c-4f77-bd95-82bf6c0c0848

--changeset_2a9a9ccb-5d0c-4f77-bd95-82bf6c0c0848
Content-Type: application/http
Content-Transfer-Encoding:binary

POST http://nrkdt58341/Temporary_Listen_Addresses/SimpleODataTestService2/Products HTTP/1.1
Content-ID: 1
Content-Type: application/atom+xml;type=entry
Content-Length: 496

&lt;entry xmlns:d=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices&quot; xmlns:m=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/metadata&quot; xmlns=&quot;http://www.w3.org/2005/Atom&quot;&gt;
  &lt;title /&gt;
  &lt;updated&gt;2012-10-15T14:57:35.5030000Z&lt;/updated&gt;
  &lt;author&gt;
    &lt;name /&gt;
  &lt;/author&gt;
  &lt;id /&gt;
  &lt;content type=&quot;application/xml&quot;&gt;
    &lt;m:properties&gt;
      &lt;d:ProductName&gt;Test1&lt;/d:ProductName&gt;
      &lt;d:UnitPrice m:type=&quot;Edm.Decimal&quot;&gt;21&lt;/d:UnitPrice&gt;
    &lt;/m:properties&gt;
  &lt;/content&gt;
&lt;/entry&gt;
--changeset_2a9a9ccb-5d0c-4f77-bd95-82bf6c0c0848--
--batch_6799b226-8c57-4bd6-b8b0-700f83cd0b71--
</pre>
***
### Insert a single entry in a batch and cancel the batch  
_Untyped syntax_
<pre>
using (var batch = new ODataBatch(serviceUri))
{
    var client = new ODataClient(batch);
    await client
        .For("Products)
        .Set(new  { ProductName = "Test1", UnitPrice = 21m })
        .InsertEntryAsync(false);
    await batch.CancelAsync();
}
</pre>
_Typed syntax_
<pre>
using (var batch = new ODataBatch(serviceUri))
{
    var client = new ODataClient(batch);
    await client
        .For&lt;Products&gt;()
        .Set(new  { ProductName = "Test1", UnitPrice = 21m })
        .InsertEntryAsync(false);
    batch.Cancel();
}
</pre>
_Dynamic syntax_
<pre>
using (var batch = new ODataBatch(serviceUri))
{
    var client = new ODataClient(batch);
    await client
        .For(x.Products)
        .Set(new  { ProductName = "Test1", UnitPrice = 21m })
        .InsertEntryAsync(false);
    batch.Cancel();
}
</pre>
No HTTP request is sent  
***
### Insert multiple entries in a batch  
_Untyped syntax_
<pre>
using (var batch = new ODataBatch(serviceUri))
{
    var client = new ODataClient(batch);
    await client
        .For("Products)
        .Set(new { ProductName = "Test3", UnitPrice = 21m })
        .InsertEntryAsync(false);
    await client
        .For("Products")
        .Set(new { ProductName = "Test4", UnitPrice = 22m })
        .InsertEntryAsync(false);
    batch.Complete();
}
</pre>
_Typed syntax_
<pre>
using (var batch = new ODataBatch(serviceUri))
{
    var client = new ODataClient(batch);
    await client
        .For&lt;Products&gt;
        .Set(new { ProductName = "Test3", UnitPrice = 21m })
        .InsertEntryAsync(false);
    await client
        .For&lt;Products&gt;
        .Set(new { ProductName = "Test4", UnitPrice = 22m })
        .InsertEntryAsync(false);
    batch.Complete();
}
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
using (var batch = new ODataBatch(serviceUri))
{
    var client = new ODataClient(batch);
    await client
        .For(x.Products)
        .Set(x.ProductName = "Test3", x.UnitPrice = 21m)
        .InsertEntryAsync(false);
    await client
        .For(x.Products)
        .Set(x.ProductName = "Test4", x.UnitPrice = 22m)
        .InsertEntryAsync(false);
    batch.Complete();
}
</pre>
Request URI: **POST /$batch**  
Request content:  
<pre>
--batch_77b3aa21-b11a-4307-b0df-36a5c566667e
Content-Type: multipart/mixed; boundary=changeset_f4b2eee4-7345-4344-b592-be7b7348e53a

--changeset_f4b2eee4-7345-4344-b592-be7b7348e53a
Content-Type: application/http
Content-Transfer-Encoding:binary

POST http://nrkdt58341/Temporary_Listen_Addresses/SimpleODataTestService2/Products HTTP/1.1
Content-ID: 1
Content-Type: application/atom+xml;type=entry
Content-Length: 496

&lt;entry xmlns:d=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices&quot; xmlns:m=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/metadata&quot; xmlns=&quot;http://www.w3.org/2005/Atom&quot;&gt;
  &lt;title /&gt;
  &lt;updated&gt;2012-10-15T15:03:45.3000000Z&lt;/updated&gt;
  &lt;author&gt;
    &lt;name /&gt;
  &lt;/author&gt;
  &lt;id /&gt;
  &lt;content type=&quot;application/xml&quot;&gt;
    &lt;m:properties&gt;
      &lt;d:ProductName&gt;Test3&lt;/d:ProductName&gt;
      &lt;d:UnitPrice m:type=&quot;Edm.Decimal&quot;&gt;21&lt;/d:UnitPrice&gt;
    &lt;/m:properties&gt;
  &lt;/content&gt;
&lt;/entry&gt;
--changeset_f4b2eee4-7345-4344-b592-be7b7348e53a
Content-Type: application/http
Content-Transfer-Encoding:binary

POST http://nrkdt58341/Temporary_Listen_Addresses/SimpleODataTestService2/Products HTTP/1.1
Content-ID: 2
Content-Type: application/atom+xml;type=entry
Content-Length: 496

&lt;entry xmlns:d=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices&quot; xmlns:m=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/metadata&quot; xmlns=&quot;http://www.w3.org/2005/Atom&quot;&gt;
  &lt;title /&gt;
  &lt;updated&gt;2012-10-15T15:03:45.3660000Z&lt;/updated&gt;
  &lt;author&gt;
    &lt;name /&gt;
  &lt;/author&gt;
  &lt;id /&gt;
  &lt;content type=&quot;application/xml&quot;&gt;
    &lt;m:properties&gt;
      &lt;d:ProductName&gt;Test4&lt;/d:ProductName&gt;
      &lt;d:UnitPrice m:type=&quot;Edm.Decimal&quot;&gt;22&lt;/d:UnitPrice&gt;
    &lt;/m:properties&gt;
  &lt;/content&gt;
&lt;/entry&gt;
--changeset_f4b2eee4-7345-4344-b592-be7b7348e53a--
--batch_77b3aa21-b11a-4307-b0df-36a5c566667e--
</pre>
***
### Insert multiple entries and create a link between them in single a batch  
_Untyped syntax_
<pre>
using (var batch = new ODataBatch(serviceUri))
{
    var client = new ODataClient(batch);
    category = await client
        .For("Categories")
        .Set(new { CategoryName = "Test15" })
        .InsertEntryAsync();
    await client
        .For("Products")
        .Set(new { ProductName = "Test16", UnitPrice = 18m, Category = category })
        .InsertEntryAsync();
    batch.Complete();
}
</pre>
_Typed syntax_
<pre>
using (var batch = new ODataBatch(serviceUri))
{
    var client = new ODataClient(batch);
    category = await client
        .For&lt;Categories&gt;()
        .Set(new { CategoryName = "Test15" })
        .InsertEntryAsync();
    await client
        .For&lt;Products&gt;()
        .Set(new { ProductName = "Test16", UnitPrice = 18m, Category = category })
        .InsertEntryAsync();
    batch.Complete();
}
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
using (var batch = new ODataBatch(serviceUri))
{
    var client = new ODataClient(batch);
    category = await client
        .For(x.Categories)
        .Set(x.CategoryName = "Test15")
        .InsertEntryAsync();
    await client
        .For(x.Products)
        .Set(x.ProductName = "Test16", x.UnitPrice = 18m, x.Category = category)
        .InsertEntryAsync();
    batch.Complete();
}
</pre>
Request URI: **POST /$batch**  
Request content:  
<pre>
--batch_6c440ee2-34a4-41a6-b891-331a5b54ee29
Content-Type: multipart/mixed; boundary=changeset_98134adc-dba3-419d-b44f-256fd4849c25

--changeset_98134adc-dba3-419d-b44f-256fd4849c25
Content-Type: application/http
Content-Transfer-Encoding:binary

POST http://nrkdt58341/Temporary_Listen_Addresses/SimpleODataTestService2/Categories HTTP/1.1
Content-ID: 1
Content-Type: application/atom+xml;type=entry
Content-Length: 441

&lt;entry xmlns:d=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices&quot; xmlns:m=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/metadata&quot; xmlns=&quot;http://www.w3.org/2005/Atom&quot;&gt;
  &lt;title /&gt;
  &lt;updated&gt;2012-10-15T15:09:14.9040000Z&lt;/updated&gt;
  &lt;author&gt;
    &lt;name /&gt;
  &lt;/author&gt;
  &lt;id /&gt;
  &lt;content type=&quot;application/xml&quot;&gt;
    &lt;m:properties&gt;
      &lt;d:CategoryName&gt;Test15&lt;/d:CategoryName&gt;
    &lt;/m:properties&gt;
  &lt;/content&gt;
&lt;/entry&gt;
--changeset_98134adc-dba3-419d-b44f-256fd4849c25
Content-Type: application/http
Content-Transfer-Encoding:binary

POST http://nrkdt58341/Temporary_Listen_Addresses/SimpleODataTestService2/Products HTTP/1.1
Content-ID: 2
Content-Type: application/atom+xml;type=entry
Content-Length: 497

&lt;entry xmlns:d=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices&quot; xmlns:m=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/metadata&quot; xmlns=&quot;http://www.w3.org/2005/Atom&quot;&gt;
  &lt;title /&gt;
  &lt;updated&gt;2012-10-15T15:09:15.0160000Z&lt;/updated&gt;
  &lt;author&gt;
    &lt;name /&gt;
  &lt;/author&gt;
  &lt;id /&gt;
  &lt;content type=&quot;application/xml&quot;&gt;
    &lt;m:properties&gt;
      &lt;d:ProductName&gt;Test16&lt;/d:ProductName&gt;
      &lt;d:UnitPrice m:type=&quot;Edm.Decimal&quot;&gt;18&lt;/d:UnitPrice&gt;
    &lt;/m:properties&gt;
  &lt;/content&gt;
&lt;/entry&gt;
--changeset_98134adc-dba3-419d-b44f-256fd4849c25
Content-Type: application/http
Content-Transfer-Encoding:binary

PUT $2/$links/Category HTTP/1.1
Content-ID: 3
Content-Type: application/xml
Content-Length: 84

&lt;uri xmlns=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/metadata&quot;&gt;$1&lt;/uri&gt;
--changeset_98134adc-dba3-419d-b44f-256fd4849c25--
--batch_6c440ee2-34a4-41a6-b891-331a5b54ee29--
</pre>
***
See also:  
[[Modifying data]]  
[OData batch processing](http://www.odata.org/documentation/batch)  