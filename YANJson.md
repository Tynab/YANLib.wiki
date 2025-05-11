### YANJson Component

The `YANJson` component is part of the YANLib library, providing a comprehensive set of utilities for JSON serialization and deserialization in .NET applications.


## Overview

YANJson offers a rich set of extension methods for converting objects to and from JSON format, supporting both string and byte array representations. It provides a fluent API for both individual objects and collections, with special handling for null values and error conditions.


## Key Features

### Object Serialization

Convert objects to JSON strings or byte arrays:

```csharp
// Serialize an object to a JSON string
var person = new Person { Id = 1, Name = "John Doe" };
string json = person.Serialize(); // Returns {"id":1,"name":"John Doe"}

// Serialize an object to a UTF-8 encoded byte array
byte[] jsonBytes = person.SerializeToBytes();
```

### Object Deserialization

Convert JSON strings or byte arrays back to objects:

```csharp
// Deserialize a JSON string to an object
string json = "{\"id\":1,\"name\":\"John Doe\"}";
Person person = json.Deserialize<Person>(); // Returns Person { Id = 1, Name = "John Doe" }

// Deserialize a UTF-8 encoded byte array to an object
byte[] jsonBytes = Encoding.UTF8.GetBytes("{\"id\":1,\"name\":\"John Doe\"}");
Person person = jsonBytes.DeserializeFromBytes<Person>();
```

### Collection Serialization

Convert collections of objects to collections of JSON strings or byte arrays:

```csharp
// Serialize a collection of objects to JSON strings
var people = new List<Person>
{
    new Person { Id = 1, Name = "John Doe" },
    new Person { Id = 2, Name = "Jane Smith" }
};

IEnumerable<string> jsonStrings = people.Serializes();

// Serialize a collection of objects to JSON byte arrays
IEnumerable<byte[]> jsonByteArrays = people.SerializesToBytes();
```

### Collection Deserialization

Convert collections of JSON strings or byte arrays back to collections of objects:

```csharp
// Deserialize a collection of JSON strings to objects
var jsonStrings = new[]
{
    "{\"id\":1,\"name\":\"John Doe\"}",
    "{\"id\":2,\"name\":\"Jane Smith\"}"
};

IEnumerable<Person> people = jsonStrings.Deserializes<Person>();

// Deserialize a collection of JSON byte arrays to objects
var jsonByteArrays = new[]
{
    Encoding.UTF8.GetBytes("{\"id\":1,\"name\":\"John Doe\"}"),
    Encoding.UTF8.GetBytes("{\"id\":2,\"name\":\"Jane Smith\"}")
};

IEnumerable<Person> people = jsonByteArrays.DeserializesFromBytes<Person>();
```

### Generic Collection Support

Work with strongly-typed collections:

```csharp
// Serialize a generic collection
List<Person> people = GetPeople();
IEnumerable<string> jsonStrings = people.Serializes();

// Serialize an array
Person[] peopleArray = GetPeopleArray();
IEnumerable<string> jsonStrings = peopleArray.Serializes();
```

### Non-Generic Collection Support

Work with non-generic collections:

```csharp
// Serialize a non-generic collection
ArrayList peopleList = new ArrayList();

peopleList.Add(new Person { Id = 1, Name = "John Doe" });
peopleList.Add(new Person { Id = 2, Name = "Jane Smith" });

IEnumerable<string> jsonStrings = peopleList.Serializes();
```

### Custom Serialization Options

Customize the serialization and deserialization behavior:

```csharp
// Create custom options
var options = new JsonSerializerOptions
{
    PropertyNamingPolicy = null, // Use original property names
    WriteIndented = true,        // Format JSON with indentation
    IgnoreNullValues = true      // Exclude null properties
};

// Use custom options for serialization
string json = person.Serialize(options);

// Use custom options for deserialization
Person person = json.Deserialize<Person>(options);
```


## Usage Examples

### Basic Serialization and Deserialization

```csharp
public class JsonHelper
{
    public string ConvertToJson<T>(T obj)
    {
        return obj.Serialize();
    }
    
    public T? ConvertFromJson<T>(string json)
    {
        return json.Deserialize<T>();
    }
    
    public byte[] ConvertToJsonBytes<T>(T obj)
    {
        return obj.SerializeToBytes();
    }
    
    public T? ConvertFromJsonBytes<T>(byte[] jsonBytes)
    {
        return jsonBytes.DeserializeFromBytes<T>();
    }
}
```

### Working with Collections

```csharp
public class JsonCollectionHelper
{
    public IEnumerable<string> ConvertCollectionToJson<T>(IEnumerable<T> collection)
    {
        return collection.Serializes();
    }
    
    public IEnumerable<T> ConvertJsonToCollection<T>(IEnumerable<string> jsonStrings)
    {
        return jsonStrings.Deserializes<T>();
    }
    
    public IEnumerable<byte[]> ConvertCollectionToJsonBytes<T>(IEnumerable<T> collection)
    {
        return collection.SerializesToBytes();
    }
    
    public IEnumerable<T> ConvertJsonBytesToCollection<T>(IEnumerable<byte[]> jsonByteArrays)
    {
        return jsonByteArrays.DeserializesFromBytes<T>();
    }
}
```

### Error Handling

```csharp
public class JsonErrorHandler
{
    public T? SafeDeserialize<T>(string json)
    {
        // YANJson handles errors internally and returns default(T) for invalid JSON
        var result = json.Deserialize<T>();
        
        if (result == null)
        {
            Console.WriteLine("Failed to deserialize JSON");
        }
        
        return result;
    }
    
    public IEnumerable<T> SafeDeserializeCollection<T>(IEnumerable<string> jsonStrings)
    {
        // YANJson handles errors for each item individually
        var results = jsonStrings.Deserializes<T>();
        
        // Filter out null results if needed
        return results.Where(item => item != null);
    }
}
```

### Custom Naming Policies

```csharp
public class JsonNamingHelper
{
    public string SerializeWithCamelCase<T>(T obj)
    {
        // Default behavior uses camel case
        return obj.Serialize();
    }
    
    public string SerializeWithPascalCase<T>(T obj)
    {
        var options = new JsonSerializerOptions
        {
            PropertyNamingPolicy = null // Use original property names (Pascal case)
        };
        
        return obj.Serialize(options);
    }
    
    public string SerializeWithSnakeCase<T>(T obj)
    {
        var options = new JsonSerializerOptions
        {
            PropertyNamingPolicy = JsonNamingPolicy.SnakeCaseUpper
        };
        
        return obj.Serialize(options);
    }
}
```

### Working with APIs

```csharp
public class ApiClient
{
    private readonly HttpClient _httpClient;
    
    public ApiClient(HttpClient httpClient)
    {
        _httpClient = httpClient;
    }
    
    public async Task<T?> GetAsync<T>(string url)
    {
        var response = await _httpClient.GetAsync(url);
        
        if (response.IsSuccessStatusCode)
        {
            var content = await response.Content.ReadAsByteArrayAsync();

            return content.DeserializeFromBytes<T>();
        }
        
        return default;
    }
    
    public async Task<bool> PostAsync<T>(string url, T data)
    {
        var jsonBytes = data.SerializeToBytes();
        var content = new ByteArrayContent(jsonBytes);
        content.Headers.ContentType = new System.Net.Http.Headers.MediaTypeHeaderValue("application/json");
        
        var response = await _httpClient.PostAsync(url, content);

        return response.IsSuccessStatusCode;
    }
    
    public async Task<IEnumerable<T>> GetCollectionAsync<T>(string url)
    {
        var response = await _httpClient.GetAsync(url);
        
        if (response.IsSuccessStatusCode)
        {
            var content = await response.Content.ReadAsStringAsync();

            return new[] { content }.Deserializes<IEnumerable<T>>().FirstOrDefault() ?? Array.Empty<T>();
        }
        
        return Array.Empty<T>();
    }
}
```

### Caching JSON Data

```csharp
public class JsonCache<T>
{
    private readonly Dictionary<string, byte[]> _cache = new();
    
    public void Add(string key, T value)
    {
        var jsonBytes = value.SerializeToBytes();

        _cache[key] = jsonBytes;
    }
    
    public T? Get(string key)
    {
        if (_cache.TryGetValue(key, out var jsonBytes))
        {
            return jsonBytes.DeserializeFromBytes<T>();
        }
        
        return default;
    }
    
    public void AddRange(string key, IEnumerable<T> values)
    {
        var jsonBytesList = values.SerializesToBytes()?.ToList();
        
        if (jsonBytesList != null)
        {
            // Store the count at the beginning
            var countBytes = BitConverter.GetBytes(jsonBytesList.Count);
            
            // Concatenate all byte arrays
            using var ms = new MemoryStream();

            ms.Write(countBytes, 0, countBytes.Length);
            
            foreach (var jsonBytes in jsonBytesList)
            {
                if (jsonBytes != null)
                {
                    var lengthBytes = BitConverter.GetBytes(jsonBytes.Length);

                    ms.Write(lengthBytes, 0, lengthBytes.Length);
                    ms.Write(jsonBytes, 0, jsonBytes.Length);
                }
            }
            
            _cache[key] = ms.ToArray();
        }
    }
    
    public IEnumerable<T>? GetRange(string key)
    {
        if (_cache.TryGetValue(key, out var data))
        {
            // Extract the individual byte arrays and deserialize them
            var byteArrays = new List<byte[]>();
            
            using var ms = new MemoryStream(data);
            using var reader = new BinaryReader(ms);
            
            var count = reader.ReadInt32();
            
            for (int i = 0; i < count; i++)
            {
                var length = reader.ReadInt32();
                var jsonBytes = reader.ReadBytes(length);

                byteArrays.Add(jsonBytes);
            }
            
            return byteArrays.DeserializesFromBytes<T>();
        }
        
        return null;
    }
}
```


## Implementation Notes

### Default Options

- **Serialization**: By default, YANJson uses camel case property naming (e.g., `propertyName` instead of `PropertyName`).
- **Deserialization**: By default, YANJson uses case-insensitive property matching, allowing JSON with different casing to be correctly deserialized.


### Null Handling

- All methods handle null inputs gracefully, typically returning `null` or `default(T)`.
- For collections, null elements are preserved in the result.


### Error Handling

- Deserialization methods catch exceptions internally and return `default(T)` instead of throwing exceptions.
- This makes the API more robust for scenarios where invalid JSON might be encountered.


### Performance Optimizations

- For large collections (1000+ elements), YANJson automatically uses parallel processing via `AsParallel()`.
- Byte array methods (`SerializeToBytes`, `DeserializeFromBytes`) are more efficient when working with binary data or network APIs.


### Memory Usage

- Collection methods return `IEnumerable<T>` to enable deferred execution and reduce memory usage.
- For very large collections, consider processing items individually if memory constraints are a concern.


### Thread Safety

- All methods are thread-safe for reading, as they don't modify the input objects.
- The underlying `System.Text.Json` serializer is also thread-safe.


### Customization

- All methods accept optional `JsonSerializerOptions` to customize the serialization and deserialization behavior.
- Common customizations include property naming policies, indentation, and handling of special values.


### Limitations

- YANJson uses `System.Text.Json` internally, which has some differences from `Newtonsoft.Json`:

- Limited support for dynamic types
- Different handling of circular references
- Different default behavior for certain types (e.g., dates)
