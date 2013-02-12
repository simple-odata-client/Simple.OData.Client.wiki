To optimize network communication OData protocol supports sending multiple updates in batches. This is not the same as wrapping updates in transactions (the underlying OData service provider may not even support transactions, and OData client would be completely unaware of this fact), however Simple.Data transactional features provide the closest match to batch updates. So if you use Simple.Data OData adaptenr and want to pack OData updates in single HTTP request, use Simple.Data transactions but be aware that this operation has no direct relationship to database transactions and their ACID principles.

Use **Commit** to send a generated OData batch to the server, otherwise use **Rollback** to cancel the current batch.
***
### Insert a single entry in a batch and commit  
<pre>
using (var tx = _db.BeginTransaction())
{
    tx.Products.Insert(ProductName: "Test1", UnitPrice: 21m);
    tx.Commit();
}
var product = _db.Products.FindByProductName("Test1");
Assert.True(product.ProductID > 0);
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
### Insert a single entry in a batch and rollback  
<pre>
using (var tx = _db.BeginTransaction())
{
    tx.Products.Insert(ProductName: "Test2", UnitPrice: 21m);
    tx.Rollback();
}
var product = _db.Products.FindByProductName("Test2");
Assert.Null(product);
</pre>
No HTTP request is sent  
***
### Insert multiple entries in a batch  
<pre>
using (var tx = _db.BeginTransaction())
{
    tx.Products.Insert(ProductName: "Test3", UnitPrice: 21m);
    tx.Products.Insert(ProductName: "Test4", UnitPrice: 22m);
    tx.Commit();
}
var product = _db.Products.FindByProductName("Test3");
Assert.Equal(21m, product.UnitPrice);
product = _db.Products.FindByProductName("Test4");
Assert.Equal(22m, product.UnitPrice);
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
<pre>
dynamic category;
using (var tx = _db.BeginTransaction())
{
    category = tx.Categories.Insert(CategoryName: "Test15");
    tx.Products.Insert(ProductName: "Test16", UnitPrice: 18m, Category: category);
    tx.Commit();
}
category = _db.Categories.FindByCategoryName("Test15");
var product = _db.Products.WithCategory().FindByProductName("Test16");
Assert.Equal(category.CategoryName, product.Category.CategoryName);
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