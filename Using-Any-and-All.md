Simple.OData.Client supports **Any** and **All** functions that can be used to create powerful OData queries.
***
### Find people having at least one trip with budget over 10000.
_Untyped syntax_
<pre>
var flights = await client
    .For("Person")
    .Filter(any(Trips,Budget gt 10000m))
    .FindEntriesAsync();
Assert.True(flights.All(x =&gt; x.Trips.Any(y =&gt; y.Budget &gt; 10000d)));
</pre>
_Typed syntax_
<pre>
var flights = await client
    .For&lt;Person&gt;()
    .Filter(x =&gt; x.Trips
        .Any(y =&gt; y.Budget &gt; 10000d))
    .Expand(x =&gt; x.Trips)
    .FindEntriesAsync();
Assert.True(flights.All(x =&gt; x.Trips.Any(y =&gt; y.Budget &gt; 10000d)));
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
IEnumerable&lt;dynamic&gt; flights = await client
    .For(x.Person)
    .Filter(x.Trips
        .Any(x.Budget &gt; 10000d))
    .Expand(x.Trips)
    .FindEntriesAsync();
Assert.True(flights.All(x => x.Trips.Any(y => y.Budget > 10000d)));
</pre>
Request URI: **GET People?$filter=Trips%2Fany%28x1%3Ax1%2FBudget%20gt%2010000.0%29**
***
### Find people having all trips with budget over 10000.
_Untyped syntax_
<pre>
var flights = await client
    .For("Person")
    .Filter(all(Trips,Budget gt 10000m))
    .FindEntriesAsync();
Assert.True(flights.All(x =&gt; x.Trips.All(y =&gt; y.Budget &gt; 10000d)));
</pre>
_Typed syntax_
<pre>
var flights = await client
    .For&lt;Person&gt;()
    .Filter(x =&gt; x.Trips
        .All(y =&gt; y.Budget &gt; 10000d))
    .Expand(x =&gt; x.Trips)
    .FindEntriesAsync();
Assert.True(flights.All(x =&gt; x.Trips.All(y =&gt; y.Budget &gt; 10000d)));
</pre>
_Dynamic syntax_
<pre>
var x = ODataDynamic.Expression;
IEnumerable&lt;dynamic&gt; flights = await client
    .For(x.Person)
    .Filter(x.Trips
        .All(x.Budget &gt; 10000d))
    .Expand(x.Trips)
    .FindEntriesAsync();
Assert.True(flights.All(x => x.Trips.All(y => y.Budget > 10000d)));
</pre>
Request URI: **GET People?$filter=Trips%2Fall%28x1%3Ax1%2FBudget%20gt%2010000.0%29**
***
See also:  
[[Retrieving data]]  
[OData URI conventions](http://www.odata.org/documentation/uri-conventions)