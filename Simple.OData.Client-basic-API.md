**Simple.OData.Client** has two APIs that can be used to retrieve and modify OData resources: basic and fluent. Each of APIs provides full set of OData protocol operations, so choice of the API depends on client application design and personal developer's preferences. Basic API consists of methods defined in **ODataClient** class:

Retrieve data:

<pre>public IEnumerable&lt;IDictionary&lt;string, object&gt;&gt; FindEntries(string commandText);
public IEnumerable&lt;IDictionary&lt;string, object&gt;&gt; FindEntries(string commandText, bool scalarResult);
public IEnumerable&lt;IDictionary&lt;string, object&gt;&gt; FindEntries(string commandText, out int totalCount);
public IEnumerable&lt;IDictionary&lt;string, object&gt;&gt; FindEntries(string commandText, bool scalarResult, out int totalCount);
public IDictionary&lt;string, object&gt; FindEntry(string commandText);
public object FindScalar(string commandText);
public IDictionary&lt;string, object&gt; GetEntry(string collection, params object[] entryKey);
public IDictionary&lt;string, object&gt; GetEntry(string collection, IDictionary&lt;string, object&gt; entryKey);</pre>

Insert data:

<pre>public IDictionary&lt;string, object&gt; InsertEntry(string collection, IDictionary&lt;string, object&gt; entryData, bool resultRequired = true);</pre>

Update data:

<pre>public int UpdateEntries(string collection, string commandText, IDictionary&lt;string, object&gt; entryData);
public int UpdateEntry(string collection, IDictionary&lt;string, object&gt; entryKey, IDictionary&lt;string, object&gt; entryData);</pre>

Delete data:

<pre>public int DeleteEntries(string collection, string commandText);
public int DeleteEntry(string collection, IDictionary&lt;string, object&gt; entryKey);</pre>

Manage relationships:

<pre>public void LinkEntry(string collection, IDictionary&lt;string, object&gt; entryKey, string linkName, IDictionary&lt;string, object&gt; linkedEntryKey);
public void UnlinkEntry(string collection, IDictionary&lt;string, object&gt; entryKey, string linkName);</pre>

Execute functions:

<pre>public IEnumerable&lt;IEnumerable&lt;IEnumerable&lt;KeyValuePair&lt;string, object&gt;&gt;&gt;&gt;  ExecuteFunction(string functionName, IDictionary&lt;string, object&gt; parameters);</pre>
***
See also:  
[[Simple.OData.Client fluent API]]  
[[Getting started with Simple.OData.Client]]  