Simple.Data method **Update** is used to create new entries in OData collections.

OData supports updates only by resource key, so in case the entry is identified by non-key properties, the adapter first issue HTTP GET request to retrieve entry's key value and then invokes HTTP DELETE request with the key value.

OData adapter tries to optimize request payload and wherever possible sends MERGE command with only the changed data instead of PUT with the whole entry content.
***
### Update a single field of a product identified by name
<pre>
_db.Products.UpdateByProductName(ProductName: "Chai", UnitPrice: 123m);
var product = _db.Products.FindByProductName("Chai");
Assert.Equal(123m, product.UnitPrice);
</pre>
Request URI: ''GET Products?$filter=ProductName+eq+%27Chai%27**  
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
### Update a product identified by the whole object
<pre>
var product = _db.Products.Insert(ProductName: "Test2", UnitPrice: 18m);
product = _db.Products.FindByProductName("Test2");
Assert.NotNull(product);
_db.Products.Delete(product);
product = _db.Products.FindByProductName("Test2");
Assert.Null(product);
</pre>
Request URI: **PUT Products(1)**  
Request content:  
<pre>
&lt;entry xmlns:d=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices&quot; xmlns:m=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/metadata&quot; xmlns=&quot;http://www.w3.org/2005/Atom&quot;&gt;
  &lt;title /&gt;
  &lt;updated&gt;2012-10-09T14:19:08.0280000Z&lt;/updated&gt;
  &lt;author&gt;
    &lt;name /&gt;
  &lt;/author&gt;
  &lt;id /&gt;
  &lt;content type=&quot;application/xml&quot;&gt;
    &lt;m:properties&gt;
      &lt;d:SupplierID m:type=&quot;Edm.Int32&quot;&gt;1&lt;/d:SupplierID&gt;
      &lt;d:CategoryID m:type=&quot;Edm.Int32&quot;&gt;1&lt;/d:CategoryID&gt;
      &lt;d:ProductName&gt;Chai&lt;/d:ProductName&gt;
      &lt;d:EnglishName&gt;Dharamsala Tea&lt;/d:EnglishName&gt;
      &lt;d:QuantityPerUnit&gt;10 boxes x 20 bags&lt;/d:QuantityPerUnit&gt;
      &lt;d:UnitPrice m:type=&quot;Edm.Decimal&quot;&gt;123&lt;/d:UnitPrice&gt;
      &lt;d:UnitsInStock m:type=&quot;Edm.Int16&quot;&gt;39&lt;/d:UnitsInStock&gt;
      &lt;d:UnitsOnOrder m:type=&quot;Edm.Int16&quot;&gt;0&lt;/d:UnitsOnOrder&gt;
      &lt;d:ReorderLevel m:type=&quot;Edm.Int16&quot;&gt;10&lt;/d:ReorderLevel&gt;
      &lt;d:Discontinued m:type=&quot;Edm.Boolean&quot;&gt;false&lt;/d:Discontinued&gt;
    &lt;/m:properties&gt;
  &lt;/content&gt;
&lt;/entry&gt;
</pre>
***
### Update a product and associated category in a single operation
<pre>
var category = _db.Categories.Insert(CategoryName: "Test1");
var product = _db.Products.Insert(ProductName: "Test2", UnitPrice: 18m, CategoryID: 1);
_db.Products.UpdateByProductName(ProductName: "Test2", UnitPrice: 19m, Category: category);
product = _db.Products.FindByProductName("Test2");
Assert.Equal(19m, product.UnitPrice);
Assert.Equal(category.CategoryID, product.CategoryID);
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
See also:  
[[Modifying data]]  
Simple.Data documentation for [Update](http://simplefx.org/simpledata/docs/pages/Modify/UpdatingData.html)