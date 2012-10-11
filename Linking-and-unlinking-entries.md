Simple.Data method **Update** is used to manage links between entries in OData collections.
***
### Update a product and link a category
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
### Update a product and unlink a category  
At the present time OData protocol does not support updating entry properties and clearing it's links in a single HTTP request (it is however possible to set links within a single HTTP request as shown in the first example). But Simple.Data OData adapter detects this condition and issues two separate requests (POST followed by DELETE).
<pre>
var category = _db.Categories.Insert(CategoryName: "Test1");
var product = _db.Products.Insert(ProductName: "Test2", UnitPrice: 18m, CategoryID: 1);
_db.Products.UpdateByProductName(ProductName: "Test2", UnitPrice: 19m, Category: null);
product = _db.Products.FindByProductName("Test2");
Assert.Equal(19m, product.UnitPrice);
Assert.Null(product.CategoryID);
</pre>
Request URI: **MERGE Products(78)**  
Request content:  
<pre>
<entry xmlns:d="http://schemas.microsoft.com/ado/2007/08/dataservices" xmlns:m="http://schemas.microsoft.com/ado/2007/08/dataservices/metadata" xmlns="http://www.w3.org/2005/Atom">
  <title />
  <updated>2012-10-11T17:11:57.3670000Z</updated>
  <author>
    <name />
  </author>
  <id />
  <content type="application/xml">
    <m:properties>
      <d:UnitPrice m:type="Edm.Decimal">19</d:UnitPrice>
    </m:properties>
  </content>
</entry>
</pre>
Request URI: **DELETE Products(78)/$links/Category**  
***
See also:  
[[Adding entries with links]]  
[[Updating entries with links]]  
[[Modifying data]]  
Simple.Data documentation for [Update](http://simplefx.org/simpledata/docs/pages/Modify/UpdatingData.html)