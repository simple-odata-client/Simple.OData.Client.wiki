**Simple.OData.Client** has two APIs that can be used to retrieve and modify OData resources: basic and fluent. Each of APIs provides full set of OData protocol operations, so choice of the API depends on client application design and personal developer's preferences. Fluent API consists of methods that can be chained to form parts of OData HTTP request. These methods are defined on an interface **ICommand** that is accessed from an **ODataClient** instance by calling **For**(&lt;collectionName&gt;). Each fluent method has return value of **IClientWithCommand** which is derived from **ICommand** and therefore can be used for further method chaining.

Here is a definition of **ICommand** interface:

<pre>public interface ICommand
{
    IClientWithCommand For(string collectionName);
    IClientWithCommand As(string derivedCollectionName);
    IClientWithCommand Key(params object[] entryKey);
    IClientWithCommand Key(IEnumerable&lt;object&gt; entryKey);
    IClientWithCommand Key(IDictionary&lt;string, object&gt; entryKey);
    IClientWithCommand Filter(string filter);
    IClientWithCommand Filter(FilterExpression expression);
    IClientWithCommand Skip(int count);
    IClientWithCommand Top(int count);
    IClientWithCommand Expand(IEnumerable&lt;string&gt; associations);
    IClientWithCommand Expand(params string[] associations);
    IClientWithCommand Select(IEnumerable&lt;string&gt; columns);
    IClientWithCommand Select(params string[] columns);
    IClientWithCommand OrderBy(IEnumerable&lt;KeyValuePair&lt;string, bool&gt;&gt; columns);
    IClientWithCommand OrderBy(params string[] columns);
    IClientWithCommand OrderByDescending(params string[] columns);
    IClientWithCommand Count();
    IClientWithCommand NavigateTo(string linkName);
    IClientWithCommand Set(object value);
    IClientWithCommand Set(IDictionary&lt;string, object&gt; value);
    IClientWithCommand Function(string functionName);
    IClientWithCommand Parameters(IDictionary&lt;string, object&gt; parameters);
}</pre>

Refer to pages describing data retrieval and modification for examples of using **Simple.OData.Client** fluent API.
***
See also:  
[[Simple.OData.Client basic API]]  
[[Getting started with Simple.OData.Client]]  