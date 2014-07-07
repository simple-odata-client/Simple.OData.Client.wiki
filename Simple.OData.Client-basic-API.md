**Simple.OData.Client** has two APIs that can be used to retrieve and modify OData resources: basic and fluent. Each of APIs provides full set of OData protocol operations, so choice of the API depends on client application design and personal developer's preferences. Basic API consists of methods defined in **ODataClient** class:

Retrieve data:

<pre>public async Task&lt;IEnumerable&lt;IDictionary&lt;string, object&gt;&gt;&gt; FindEntriesAsync(string commandText);
public async Task&lt;IEnumerable&lt;IDictionary&lt;string, object&gt;&gt;&gt; FindEntriesAsync(string commandText, bool scalarResult);
public async Task&lt;IEnumerable&lt;IDictionary&lt;string, object&gt;&gt;&gt; FindEntriesAsync(string commandText, out int totalCount);
public async Task&lt;IEnumerable&lt;IDictionary&lt;string, object&gt;&gt;&gt; FindEntriesAsync(string commandText, bool scalarResult, out int totalCount);
public async Task&lt;IDictionary&lt;string, object&gt;&gt; FindEntryAsync(string commandText);
public async Task&lt;object&gt; FindScalarAsync(string commandText);
public async Task&lt;IDictionary&lt;string, object&gt;&gt; GetEntryAsync(string collection, params object[] entryKey);
public async Task&lt;IDictionary&lt;string, object&gt;&gt; GetEntryAsync(string collection, IDictionary&lt;string, object&gt; entryKey);</pre>

Insert data:

<pre>public async Task&lt;IDictionary&lt;string, object&gt;&gt; InsertEntryAsync(string collection, IDictionary&lt;string, object&gt; entryData, bool resultRequired = true);</pre>

Update data:

<pre>public async Task&lt;int&gt; UpdateEntriesAsync(string collection, string commandText, IDictionary&lt;string, object&gt; entryData);
public async Task&lt;int&gt; UpdateEntryAsync(string collection, IDictionary&lt;string, object&gt; entryKey, IDictionary&lt;string, object&gt; entryData);</pre>

Delete data:

<pre>public async Task&lt;int&gt; DeleteEntriesAsync(string collection, string commandText);
public async Task&lt;int&gt; DeleteEntryAsync(string collection, IDictionary&lt;string, object&gt; entryKey);</pre>

Manage relationships:

<pre>public async Task LinkEntryAsync(string collection, IDictionary&lt;string, object&gt; entryKey, string linkName, IDictionary&lt;string, object&gt; linkedEntryKey);
public async Task UnlinkEntryAsync(string collection, IDictionary&lt;string, object&gt; entryKey, string linkName);</pre>

Execute functions:

<pre>public async Task&lt;IEnumerable&lt;IDictionary&lt;string, object&gt;&gt;&gt;  ExecuteFunctionAsync(string functionName, IDictionary&lt;string, object&gt; parameters);</pre>
<pre>public async Task&lt;T&gt;  ExecuteFunctionAsScalarAsync(string functionName, IDictionary&lt;string, object&gt; parameters);</pre>
<pre>public async Task&lt;T[]&gt;  ExecuteFunctionAsScalarAsync(string functionName, IDictionary&lt;string, object&gt; parameters);</pre>
***
See also:  
[[Simple.OData.Client fluent API]]  
[[Getting started with Simple.OData.Client]]  