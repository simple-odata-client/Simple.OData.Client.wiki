OData supports deletions only by resource key, so in case the entry is identified by non-key properties or multiple entries should be deleted, corresponding entry keys should first be retrieved on a client side and only then Delete request can be invoked for each key value. Simple.OData.Client simplifies non-key and multiple entry deletion by supporting passing an OData filter expression to a delete operation. Bear in mind however that filter-based deletions will typicall result in execution of multiple OData requests.
***
### Delete a product by key
<pre>
client
    .For("Products")
    .Key(1)
    .DeleteEntry();
</pre>
Request URI: **DELETE Products(1)**
***
### Delete multiple products
<pre>
var x = ODataFilter.Expression;
client
    .For("Products")
    .Filter(x.ProductName.Length() == 4)
    .DeleteEntries();
</pre>
Request URI: **N/A** (separate **DELETE** request for each entry matching search criteria)  
***
See also:  
[[Modifying data]]  
