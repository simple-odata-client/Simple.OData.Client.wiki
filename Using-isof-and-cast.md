OData protocol defines functions **isof** and **cast** that can be used to filter and cast resources and its properties to the specified type. Simple.OData.Client has support for these functions for all its syntax flavors.
***
### Filter transport entities by those of a type _Ship_.
_Untyped syntax_
<pre>
var transport = await client
    .For("Transport")
    .Filter("isof('NorthwindModel.Ships')")
    .FindEntryAsync();
Assert.Equal("Titanic", transport["ShipName"]);
</pre>
_Typed syntax_
<pre>
var transport = await client
    .For&lt;Transport&gt;()
    .Filter(x =&gt; x is Ship)
    .As&lt;Ship&gt;()
    .FindEntryAsync();
Assert.Equal("Titanic", transport.ShipName);
</pre>
_Dynamic syntax_
</pre>
var x = ODataDynamic.Expression;
var transport = await client
    .For(x.Transport)
    .Filter(x.Is(typeof(Ship)))
    .FindEntryAsync();
Assert.Equal("Titanic", transport.ShipName);
</pre>
Request URI: **GET Transport?$filter=isof%28%27NorthwindModel.Ships%27%29**
***See also:  
[[Retrieving data]]  
[OData URI conventions](http://www.odata.org/documentation/uri-conventions)