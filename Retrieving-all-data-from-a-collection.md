### Retrieve all products

#### Untyped syntax

```csharp
var products = await _client
    .For("Products")
    .FindEntriesAsync();
Assert.NotEmpty(products);
```

#### Typed syntax

```csharp
var products = await _client
    .For<Products>()
    .FindEntriesAsync();
Assert.NotEmpty(products);
```

#### Dynamic syntax

```csharp
var x = ODataDynamic.Expression;
var products = await _client
    .For(x => x.Products)
    .FindEntriesAsync();
Assert.NotEmpty(products);
```

Request URI: **GET Products**
***

### Retrieve product total count

#### Untyped syntax

```csharp
var count = await _client
    .For("Products")
    .Count()
    .FindScalarAsync();
Assert.True(count > 0);
```

#### Typed syntax

```csharp
var count = await _client
    .For<Products>()
    .Count()
    .FindScalarAsync<int>();
Assert.True(count > 0);
```

#### Dynamic syntax

```csharp
var x = ODataDynamic.Expression;
var count = await _client
    .For(x => x.Products)
    .Count()
    .FindScalarAsync();
Assert.True(count > 0);
```

Request URI: **GET Products/$count**
***

### Retrieve all products with total count and take the first row in a single operation

#### Untyped syntax

```csharp
Promise<int> count;
var products = await _client
    .For("Products")
    .FindEntriesAsync(true, out count);
Assert.NotEmpty(products);
Assert.True(count > 1);
```

#### Typed syntax

```csharp
Promise<int> count;
var products = await _client
    .For<Products>()
    .FindEntriesAsync(true, out count);
Assert.NotEmpty(products);
Assert.True(count > 1);
```

#### Dynamic syntax

```csharp
Promise<int> count;
var x = ODataDynamic.Expression;
var products = await _client
    .For(x => x.Products)
    .FindEntriesAsync(true, out count);
Assert.NotEmpty(products);
Assert.True(count > 1);
```

Request URI: **GET Products?$top=1&$inlinecount=allpages**
***
See also:  
[[Retrieving data]]  

can I edit this file?