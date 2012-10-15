Simple.Data method **Update** is used to manage links between entries in OData collections.
***
### Link a product to a category  
<pre>
var category = _db.Categories.Insert(CategoryName: "Test1");
var product = _db.Products.Insert(ProductName: "Test2", UnitPrice: 18m);
_db.Products.UpdateByProductName(ProductName: "Test2", Category: category);
product = _db.Products.FindByProductName("Test2");
Assert.Equal(category.CategoryID, product.CategoryID);
category = _db.Category.WithProducts().FindByCategoryName("Test1");
Assert.True(category.Products.Count == 1);
</pre>
Request URI: **PUT Products(79)/$links/Category**  
Request content:  
<pre>
&lt;uri xmlns=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/metadata&quot;&gt;Categories(10)&lt;/uri&gt;
</pre>
***
### Link a product to a different category  
<pre>
var category = _db.Categories.Insert(CategoryName: "Test1");
var product = _db.Products.Insert(ProductName: "Test2", UnitPrice: 18m, CategoryID : 1);
_db.Products.UpdateByProductName(ProductName: "Test2", Category: category);
product = _db.Products.FindByProductName("Test2");
Assert.Equal(category.CategoryID, product.CategoryID);
category = _db.Category.WithProducts().FindByCategoryName("Test1");
Assert.True(category.Products.Count == 1);
</pre>
Request URI: **PUT Products(80)/$links/Category**  
Request content:  
<pre>
&lt;uri xmlns=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/metadata&quot;&gt;Categories(11)&lt;/uri&gt;
</pre>
***
### Unlink a product from a category  
<pre>
var category = _db.Categories.Insert(CategoryName: "Test6");
var product = _db.Products.Insert(ProductName: "Test7", UnitPrice: 18m, Category: category);
product = _db.Products.FindByProductName("Test7");
_db.Products.UpdateByProductName(ProductName: "Test7", Category: category);
product = _db.Products.FindByProductName("Test7");
Assert.Equal(category.CategoryID, product.CategoryID);
_db.Products.UpdateByProductName(ProductName: "Test7", Category: null);
product = _db.Products.FindByProductName("Test7");
Assert.Null(product.CategoryID);
</pre>
Request URI: **DELETE Products(81)/$links/Category**  
***
### Link a category to multiple products    
<pre>
var category = _db.Categories.Insert(CategoryName: "Test3");
var product1 = _db.Products.Insert(ProductName: "Test4", UnitPrice: 21m, CategoryID: 1);
var product2 = _db.Products.Insert(ProductName: "Test5", UnitPrice: 22m, CategoryID: 1);
_db.Categories.UpdateByCategoryName(CategoryName: "Test3", Products: new[] { product1, product2 });
category = _db.Category.WithProducts().FindByCategoryName("Test3");
Assert.Equal(2, category.Products.Count);
</pre>
Request URI: **MERGE Categories(13)/$links/Products**  
Request content:
<pre>
&lt;entry xmlns:d=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices&quot; xmlns:m=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/metadata&quot; xmlns=&quot;http://www.w3.org/2005/Atom&quot;&gt;
  &lt;title /&gt;
  &lt;updated&gt;2012-10-15T14:45:21.7200000Z&lt;/updated&gt;
  &lt;author&gt;
    &lt;name /&gt;
  &lt;/author&gt;
  &lt;id /&gt;
  &lt;content type=&quot;application/xml&quot;&gt;
    &lt;m:properties /&gt;
  &lt;/content&gt;
  &lt;link rel=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/related/Products&quot; type=&quot;application/atom+xml;type=Entry&quot; title=&quot;Products&quot; href=&quot;Products(110)&quot; /&gt;
  &lt;link rel=&quot;http://schemas.microsoft.com/ado/2007/08/dataservices/related/Products&quot; type=&quot;application/atom+xml;type=Entry&quot; title=&quot;Products&quot; href=&quot;Products(111)&quot; /&gt;
&lt;/entry&gt;
</pre>
***
See also:  
[[Adding entries with links]]  
[[Updating entries with links]]  
[[Modifying data]]  
Simple.Data documentation for [Update](http://simplefx.org/simpledata/docs/pages/Modify/UpdatingData.html)