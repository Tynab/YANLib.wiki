### YANEnumerable Component

The `YANEnumerable` component is part of the YANLib library, providing a comprehensive set of utilities for converting collections of objects to strongly-typed collections in .NET applications.


## Overview

YANEnumerable offers extension methods for converting collections of objects to arrays, lists, hash sets, dictionaries, lookups, and their immutable counterparts. It supports both generic and non-generic collections, as well as arrays, making it easy to work with heterogeneous data sources and convert them to strongly-typed collections.


## Key Features

### Collection Conversion

Convert collections of objects to strongly-typed collections:

```csharp
// Convert a collection of objects to an array of integers
IEnumerable<object?> input = ["1", "2", "3"];
int[] result = input.ToArray<int>(); // Returns [1, 2, 3]

// Convert a collection of objects to a list of integers
List<int> resultList = input.ToList<int>(); // Returns [1, 2, 3]

// Convert a collection of objects to a hash set of integers
HashSet<int> resultSet = input.ToHashSet<int>(); // Returns {1, 2, 3}
```

### Params Array Overloads

Convert arrays of objects using params array overloads:

```csharp
// Convert a params array of objects to an array of integers
int[] result = YANEnumerable.ToArray<int>("1", 2, "3.5"); // Returns [1, 2, 3]

// Convert a params array of objects to a list of integers
List<int> resultList = YANEnumerable.ToList<int>("1", 2, "3.5"); // Returns [1, 2, 3]

// Convert a params array of objects to a hash set of integers
HashSet<int> resultSet = YANEnumerable.ToHashSet<int>("1", 2, "3.5"); // Returns {1, 2, 3}
```

### Non-Generic Collection Support

Convert non-generic collections to strongly-typed collections:

```csharp
// Convert a non-generic collection to an array of integers
System.Collections.ArrayList input = ["1", 2, "3.5"];
int[] result = input.ToArray<int>(); // Returns [1, 2, 3]

// Convert a non-generic collection to a list of integers
List<int> resultList = input.ToList<int>(); // Returns [1, 2, 3]

// Convert a non-generic collection to a hash set of integers
HashSet<int> resultSet = input.ToHashSet<int>(); // Returns {1, 2, 3}
```

### Dictionary and Lookup Conversion

Convert collections of objects to dictionaries and lookups:

```csharp
// Convert a collection of objects to a dictionary
var items = new[]
{
    new { Id = 1, Name = "Item1" },
    new { Id = 2, Name = "Item2" },
    new { Id = 3, Name = "Item3" }
};

var dictionary = items.ToDictionary<dynamic, int, string, int, string>(
    item => item.Id,
    item => item.Name
); // Returns {1: "Item1", 2: "Item2", 3: "Item3"}

// Convert a collection of objects to a lookup
var itemsWithDuplicates = new[]
{
    new { Id = 1, Name = "Item1" },
    new { Id = 1, Name = "Item1-Duplicate" },
    new { Id = 2, Name = "Item2" }
};

var lookup = itemsWithDuplicates.ToLookup<dynamic, int, string, int, string>(
    item => item.Id,
    item => item.Name
); // Returns a lookup with keys 1 and 2, where key 1 has values ["Item1", "Item1-Duplicate"]
```

### Immutable Collection Support

Convert collections of objects to immutable collections:

```csharp
// Convert a collection of objects to an immutable array
IEnumerable<object?> input = ["1", "2", "3"];
ImmutableArray<int> result = input.ToImmutableArray<int>(); // Returns [1, 2, 3]

// Convert a collection of objects to an immutable list
ImmutableList<int> resultList = input.ToImmutableList<int>(); // Returns [1, 2, 3]

// Convert a collection of objects to an immutable hash set
ImmutableHashSet<int> resultSet = input.ToImmutableHashSet<int>(); // Returns {1, 2, 3}

// Convert a collection of objects to an immutable stack
ImmutableStack<int> resultStack = input.ToImmutableStack<int>(); // Returns a stack with 3, 2, 1 (LIFO)

// Convert a collection of objects to an immutable queue
ImmutableQueue<int> resultQueue = input.ToImmutableQueue<int>(); // Returns a queue with 1, 2, 3 (FIFO)

// Convert a collection of objects to an immutable sorted set
ImmutableSortedSet<int> resultSortedSet = input.ToImmutableSortedSet<int>(); // Returns {1, 2, 3} (sorted)
```

### Immutable Dictionary and Sorted Dictionary Conversion

Convert collections of objects to immutable dictionaries and sorted dictionaries:

```csharp
// Convert a collection of objects to an immutable dictionary
var items = new[]
{
    new { Id = 1, Name = "Item1" },
    new { Id = 2, Name = "Item2" },
    new { Id = 3, Name = "Item3" }
};

var immutableDictionary = items.ToImmutableDictionary<dynamic, int, string, int, string>(
    item => item.Id,
    item => item.Name
); // Returns an immutable dictionary {1: "Item1", 2: "Item2", 3: "Item3"}

// Convert a collection of objects to an immutable sorted dictionary
var unsortedItems = new[]
{
    new { Id = 3, Name = "Item3" },
    new { Id = 1, Name = "Item1" },
    new { Id = 2, Name = "Item2" }
};

var immutableSortedDictionary = unsortedItems.ToImmutableSortedDictionary<dynamic, int, string, int, string>(
    item => item.Id,
    item => item.Name
); // Returns an immutable sorted dictionary {1: "Item1", 2: "Item2", 3: "Item3"} (sorted by key)
```


## Usage Examples

### Basic Collection Conversion

```csharp
// Convert a mixed collection of objects to integers
var mixedCollection = new object[] { "1", 2, "3.5", 4, "five" };

// Convert to array
int[] intArray = mixedCollection.ToArray<int>(); // [1, 2, 3, 4, 0]

// Convert to list
List<int> intList = mixedCollection.ToList<int>(); // [1, 2, 3, 4, 0]

// Convert to hash set (removes duplicates)
HashSet<int> intSet = new object[] { "1", "1", 1, "2" }.ToHashSet<int>(); // {1, 2}
```

### Working with Non-Generic Collections

```csharp
public class LegacyDataProcessor
{
    public List<int> ProcessLegacyData(System.Collections.ArrayList legacyData)
    {
        // Convert the non-generic collection to a strongly-typed list
        return legacyData.ToList<int>();
    }
    
    public Dictionary<int, string> ProcessLegacyDictionary(System.Collections.Hashtable legacyDictionary)
    {
        // Convert the non-generic dictionary to a strongly-typed dictionary
        var result = new Dictionary<int, string>();
        
        foreach (System.Collections.DictionaryEntry entry in legacyDictionary)
        {
            var key = entry.Key.ToString().Parse<int>();
            var value = entry.Value?.ToString() ?? string.Empty;

            result[key] = value;
        }
        
        return result;
    }
}
```

### Data Import and Conversion

```csharp
public class DataImporter
{
    public List<Product> ImportProducts(IEnumerable<Dictionary<string, object>> rawData)
    {
        var products = new List<Product>();
        
        foreach (var item in rawData)
        {
            if (item.TryGetValue("id", out var id) && 
                item.TryGetValue("name", out var name) && 
                item.TryGetValue("price", out var price))
            {
                products.Add(new Product
                {
                    Id = id.Parse<int>(),
                    Name = name?.ToString() ?? string.Empty,
                    Price = price.Parse<decimal>()
                });
            }
        }
        
        return products;
    }
    
    public Dictionary<int, Product> CreateProductLookup(IEnumerable<object> rawProducts)
    {
        // Convert a collection of dynamic objects to a dictionary
        return rawProducts.ToDictionary<dynamic, int, Product, int, dynamic>(
            item => item.Id,
            item => new Product
            {
                Id = item.Id,
                Name = item.Name,
                Price = item.Price
            }
        );
    }
}

public class Product
{
    public int Id { get; set; }

    public string Name { get; set; } = string.Empty;

    public decimal Price { get; set; }
}
```

### Working with Immutable Collections

```csharp
public class ConfigurationManager
{
    public ImmutableDictionary<string, string> LoadConfiguration(IEnumerable<object> configItems)
    {
        // Convert a collection of dynamic objects to an immutable dictionary
        return configItems.ToImmutableDictionary<dynamic, string, string, string, string>(
            item => item.Key,
            item => item.Value
        );
    }
    
    public ImmutableList<string> GetAllowedValues(IEnumerable<object> values)
    {
        // Convert a collection of objects to an immutable list
        return values.ToImmutableList<string>();
    }
    
    public ImmutableSortedSet<int> GetSortedIds(IEnumerable<object> ids)
    {
        // Convert a collection of objects to an immutable sorted set
        return ids.ToImmutableSortedSet<int>();
    }
}
```

### Converting JSON Data

```csharp
public class JsonDataProcessor
{
    public List<Customer> ProcessCustomerData(string json)
    {
        // Parse JSON to dynamic objects
        var dynamicData = JsonSerializer.Deserialize<List<Dictionary<string, object>>>(json);
        
        // Convert to strongly-typed list
        var customers = new List<Customer>();
        
        foreach (var item in dynamicData)
        {
            customers.Add(new Customer
            {
                Id = item["id"].Parse<int>(),
                Name = item["name"].ToString(),
                Email = item["email"].ToString(),
                Orders = ((JsonElement)item["orders"]).EnumerateArray()
                    .ToArray<Order>() // Convert JSON array to array of Orders
            });
        }
        
        return customers;
    }
    
    public Dictionary<int, List<Order>> GetOrdersByCustomerId(string json)
    {
        // Parse JSON to dynamic objects
        var dynamicData = JsonSerializer.Deserialize<List<Dictionary<string, object>>>(json);
        
        // Group orders by customer ID
        var result = new Dictionary<int, List<Order>>();
        
        foreach (var item in dynamicData)
        {
            var customerId = item["customerId"].Parse<int>();
            var orders = ((JsonElement)item["orders"]).EnumerateArray()
                .ToList<Order>(); // Convert JSON array to list of Orders
                
            result[customerId] = orders;
        }
        
        return result;
    }
}

public class Customer
{
    public int Id { get; set; }

    public string Name { get; set; } = string.Empty;

    public string Email { get; set; } = string.Empty;

    public Order[] Orders { get; set; } = [];
}

public class Order
{
    public int Id { get; set; }

    public decimal Amount { get; set; }

    public DateTime Date { get; set; }
}
```

### Working with Lookups

```csharp
public class DataAnalyzer
{
    public ILookup<string, int> AnalyzeData(IEnumerable<object> data)
    {
        // Convert a collection of dynamic objects to a lookup
        return data.ToLookup<dynamic, string, int, string, int>(
            item => item.Category,
            item => item.Value
        );
    }
    
    public Dictionary<string, double> CalculateAveragesByCategory(IEnumerable<object> data)
    {
        // Convert to lookup first
        var lookup = data.ToLookup<dynamic, string, int, string, int>(
            item => item.Category,
            item => item.Value
        );
        
        // Calculate averages
        var result = new Dictionary<string, double>();
        
        foreach (var grouping in lookup)
        {
            result[grouping.Key] = grouping.Average();
        }
        
        return result;
    }
}
```

### Converting CSV Data

```csharp
public class CsvProcessor
{
    public List<SalesRecord> ProcessSalesData(string csvContent)
    {
        var lines = csvContent.Split('\n');
        var salesRecords = new List<SalesRecord>();
        
        // Skip header
        for (var i = 1; i < lines.Length; i++)
        {
            if (string.IsNullOrWhiteSpace(lines[i]))
                continue;
                
            var columns = lines[i].Split(',');
            
            // Convert array of strings to strongly-typed object
            salesRecords.Add(new SalesRecord
            {
                OrderId = columns[0].Parse<int>(),
                ProductId = columns[1].Parse<int>(),
                Quantity = columns[2].Parse<int>(),
                UnitPrice = columns[3].Parse<decimal>(),
                OrderDate = columns[4].Parse<DateTime>()
            });
        }
        
        return salesRecords;
    }
    
    public Dictionary<int, List<SalesRecord>> GetSalesByProductId(string csvContent)
    {
        var salesRecords = ProcessSalesData(csvContent);
        
        // Group sales by product ID
        var result = new Dictionary<int, List<SalesRecord>>();
        
        foreach (var record in salesRecords)
        {
            if (!result.TryGetValue(record.ProductId, out var records))
            {
                records = new List<SalesRecord>();
                result[record.ProductId] = records;
            }
            
            records.Add(record);
        }
        
        return result;
    }
}

public class SalesRecord
{
    public int OrderId { get; set; }

    public int ProductId { get; set; }

    public int Quantity { get; set; }

    public decimal UnitPrice { get; set; }

    public DateTime OrderDate { get; set; }
}
```


## Implementation Notes

- All methods handle null values gracefully, returning empty collections for null inputs
- The component uses the `Parse` and `Parses` methods from `YANUnmanaged` for type conversion
- Dictionary and lookup methods filter the input collection to include only elements of the specified type
- Immutable collection methods return empty immutable collections for null inputs
- All methods are implemented as extension methods for easy chaining
- The component supports both generic and non-generic collections, as well as arrays
- Duplicate elements are preserved in arrays and lists, but removed in hash sets and sorted sets
- Dictionary methods throw an exception if duplicate keys are encountered after parsing
- Lookup methods preserve multiple elements with the same key
