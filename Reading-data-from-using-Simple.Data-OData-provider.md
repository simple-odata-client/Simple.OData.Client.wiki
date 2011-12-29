Find single result:
<pre>
var package = db.Packages.FindByTitle("Simple.Data.OData");
Console.WriteLine(package.Title);

package = db.Packages.FindByTitleAndVersion("Simple.Data.OData", "0.1.1.2");
Console.WriteLine(package.Title);
</pre>

Find multiple results:
<pre>
IEnumerable&lt;dynamic&gt; packages = db.Packages.FindAllByTitle("Simple.Data.OData");
packages.ToList().ForEach(x => Console.WriteLine(x.Title + " " + x.Version));

packages = db.Packages.FindAll(db.Packages.Version == "1.0.0.0");
packages.ToList().ForEach(x => Console.WriteLine(x.Title + " " + x.Version));
</pre>

Select column subset:
<pre>
IEnumerable&lt;dynamic&gt; packages = db.Packages
    .FindAllByTitle("Simple.Data.OData")
    .Select(db.Packages.Version);
Console.WriteLine(package.Version);
</pre>

Limit number of results using Skip and Take:
<pre>
IEnumerable&lt;dynamic&gt; packages = packages = db.Packages
    .FindAllByTitle("Simple.Data.OData")
    .Take(1);
packages.ToList().ForEach(x => Console.WriteLine(x.Title + " " + x.Version));

packages = db.Packages
    .FindAllByTitle("Simple.Data.OData")
    .Skip(1)
    .Take(1);
packages.ToList().ForEach(x => Console.WriteLine(x.Title + " " + x.Version));
</pre>

Order retrieved results:
<pre>
IEnumerable&lt;dynamic&gt; packages = db.Packages
    .FindAllByTitle("Simple.Data.OData")
    .OrderByDescending(db.Packages.Version);
packages.ToList().ForEach(x => Console.WriteLine(x.Title + " " + x.Version));
</pre>
