Simple.Data method **Insert** is used to create new entries in OData collections.
***
### Insert a product with associated category specified by CategoryID
<pre>
var category = _db.Categories.Insert(CategoryName: "Test3");
var product = _db.Products.Insert(ProductName: "Test4", UnitPrice: 18m, CategoryID: category.CategoryID);
Assert.Equal("Test4", product.ProductName);
Assert.Equal(category.CategoryID, product.CategoryID);
category = _db.Category.WithProducts().FindByCategoryName("Test3");
Assert.True(category.Products.Count == 1);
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
var category = _db.Categories.Insert(CategoryName: "Test5");
var product = _db.Products.Insert(ProductName: "Test6", UnitPrice: 18m, Category: category);
Assert.Equal("Test6", product.ProductName);
Assert.Equal(category.CategoryID, product.CategoryID);
category = _db.Category.WithProducts().FindByCategoryName("Test5");
Assert.True(category.Products.Count == 1);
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

### Insert a product specified by object that contains the associated category
<pre>
var category = _db.Categories.Insert(CategoryName: "Test7");
var productRecord = new { ProductName = "Test8", UnitPrice = 18m, Category = category};
var product = _db.Products.Insert(productRecord);
Assert.Equal("Test8", product.ProductName);
Assert.Equal(category.CategoryID, product.CategoryID);
category = _db.Category.WithProducts().FindByCategoryName("Test7");
Assert.True(category.Products.Count == 1);
</pre>
Request URI: **POST Products**  
Request content:
<pre>
&lt;entry xmlns:d=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices&quot; xmlns:m=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/metadata&quot; xmlns=&quot;http://www.w3.org/2005/Atom&quot;&gt;
  &lt;title /&gt;
  &lt;updated&gt;2012-10-08T14:46:37.9520000Z&lt;/updated&gt;
  &lt;author&gt;
    &lt;name /&gt;
  &lt;/author&gt;
  &lt;id /&gt;
  &lt;content type=&quot;application/xml&quot;&gt;
    &lt;m:properties&gt;
      &lt;d:ProductName&gt;Test8&lt;/d:ProductName&gt;
      &lt;d:UnitPrice m:type=&quot;Edm.Decimal&quot;&gt;18&lt;/d:UnitPrice&gt;
    &lt;/m:properties&gt;
  &lt;/content&gt;
  &lt;link rel=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/related/Category&quot; type=&quot;application/atom+xml;type=Entry&quot; title=&quot;Category&quot; href=&quot;Categories(12)&quot; /&gt;
&lt;/entry&gt;
</pre>
***
See also:  
[[Adding entries]]  
[[Linking and unlinking entries]]  
[[Modifying data]]  
Simple.Data documentation for [Insert](http://simplefx.org/simpledata/docs/pages/Modify/AddingData.html)