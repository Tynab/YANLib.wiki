### YANObject Component

The `YANObject` component is part of the YANLib library, providing a comprehensive set of utilities for object operations, validation, and manipulation in .NET applications.


## Overview

YANObject offers extension methods for checking object state, comparing objects, and manipulating object properties. It includes methods for determining if objects are null, have default values, or if their properties meet certain conditions. The component also provides utilities for working with collections of objects and for manipulating object properties.


## Key Features

### Object State Validation

Check if objects are null or have default values:

```csharp
// Check if an object is null
object? obj = null;
bool isNull = obj.IsNull(); // Returns true

// Check if an object is not null
object? obj2 = new();
bool isNotNull = obj2.IsNotNull(); // Returns true

// Check if a value has its default value
int value = 0;
bool isDefault = value.IsDefault(); // Returns true

// Check if a value does not have its default value
int value2 = 42;
bool isNotDefault = value2.IsNotDefault(); // Returns true
```

### Collection Validation

Check if collections are null, empty, or contain elements with specific properties:

```csharp
// Check if a collection is null or empty
IEnumerable<int>? numbers = null;
bool isNullEmpty = numbers.IsNullEmpty(); // Returns true

// Check if a collection is not null and not empty
IEnumerable<int> numbers2 = [1, 2, 3];
bool isNotNullEmpty = numbers2.IsNotNullEmpty(); // Returns true

// Check if all elements in a collection are null
IEnumerable<string?> strings = [null, null, null];
bool allNull = strings.AllNull(); // Returns true

// Check if any element in a collection is null
IEnumerable<string?> strings2 = ["test", null, "example"];
bool anyNull = strings2.AnyNull(); // Returns true
```

### Property Validation

Check if object properties have default values or meet specific conditions:

```csharp
// Check if all properties of an object have default values
var person = new Person(); // All properties have default values
bool allDefault = person.AllPropertiesDefault(); // Returns true

// Check if any property of an object does not have its default value
var person2 = new Person { Name = "John" };
bool anyNotDefault = person2.AnyPropertiesNotDefault(); // Returns true

// Check if specific properties of an object have default values
var person3 = new Person { Name = "John", Age = 0 };
bool ageDefault = person3.AllPropertiesDefault(["Age"]); // Returns true
```

### Object Manipulation

Manipulate object properties and create copies:

```csharp
// Change the time zone of all DateTime properties in an object
var event = new Event { 
    Title = "Meeting", 
    StartTime = new DateTime(2023, 1, 1, 12, 0, 0, DateTimeKind.Utc) 
};

var localEvent = event.ChangeTimeZoneAllProperty(0, 7); // Convert from UTC to UTC+7

// Create a shallow copy of an object
var original = new Person { Name = "John", Age = 30 };
var copy = original.Copy(); // Creates a new Person with the same property values
```


## Usage Examples

### Basic Object Validation

```csharp
public class DataValidator
{
    public bool IsValidData(object? data)
    {
        // Check if data is not null
        if (data.IsNull())
        {
            return false;
        }
        
        // For string data, check if it's not empty
        if (data is string str)
        {
            return !str.IsNullOrEmpty();
        }
        
        // For numeric data, check if it's not the default value
        if (data is int intValue)
        {
            return intValue.IsNotDefault();
        }
        
        // For complex objects, check if any property has a non-default value
        return data.AnyPropertiesNotDefault();
    }
}
```

### Working with Collections

```csharp
public class CollectionProcessor
{
    public List<T> FilterValidItems<T>(IEnumerable<T?> items) where T : class
    {
        // Skip null or default items
        return items
            .Where(item => item.IsNotNull() && item.AnyPropertiesNotDefault())
            .ToList();
    }
    
    public bool AreAllItemsValid<T>(IEnumerable<T?> items) where T : class
    {
        // Check if all items are not null and have all required properties set
        return items.AllNotNull() && items.AllPropertiesNotDefaults(["Name", "Id"]);
    }
    
    public void ProcessItems<T>(IEnumerable<T?> items) where T : class
    {
        // Skip processing if collection is null or empty
        if (items.IsNullEmpty())
        {
            return;
        }
        
        foreach (var item in items)
        {
            // Skip null items
            if (item.IsNull())
            {
                continue;
            }
            
            // Process only items with non-default values
            if (item.AnyPropertiesNotDefault())
            {
                // Process item
            }
        }
    }
}
```

### Form Validation

```csharp
public class FormValidator
{
    public bool IsFormComplete(UserForm form)
    {
        // Check if form is not null
        if (form.IsNull())
        {
            return false;
        }
        
        // Check if all required fields are filled (not default)
        return form.AllPropertiesNotDefault(["Username", "Email", "Password"]);
    }
    
    public List<string> GetEmptyRequiredFields(UserForm form)
    {
        var emptyFields = new List<string>();
        
        if (form.IsNull())
        {
            return ["All fields are required"];
        }
        
        // Check each required field
        if (form.Username.IsNullOrEmpty())
        {
            emptyFields.Add("Username");
        }
        
        if (form.Email.IsNullOrEmpty())
        {
            emptyFields.Add("Email");
        }
        
        if (form.Password.IsNullOrEmpty())
        {
            emptyFields.Add("Password");
        }
        
        return emptyFields;
    }
}

public class UserForm
{
    public string? Username { get; set; }

    public string? Email { get; set; }

    public string? Password { get; set; }

    public string? PhoneNumber { get; set; } // Optional

    public string? Address { get; set; } // Optional
}
```

### Data Transfer Object (DTO) Validation

```csharp
public class DtoValidator
{
    public bool IsValidForCreation<T>(T dto) where T : class
    {
        // For creation, all required properties should not have default values
        return dto.IsNotNull() && dto.AllPropertiesNotDefault(GetRequiredProperties<T>());
    }
    
    public bool IsValidForUpdate<T>(T dto) where T : class
    {
        // For update, at least one property should not have default value
        return dto.IsNotNull() && dto.AnyPropertiesNotDefault();
    }
    
    private string[] GetRequiredProperties<T>() where T : class
    {
        // This could be implemented using reflection or a predefined mapping
        return typeof(T).Name switch
        {
            "UserDto" => ["Username", "Email"],
            "ProductDto" => ["Name", "Price"],
            "OrderDto" => ["OrderDate", "CustomerId"],
            _ => []
        };
    }
}
```

### Working with DateTime Properties

```csharp
public class DateTimeProcessor
{
    public T ConvertToLocalTime<T>(T entity, int sourceTimezoneOffset = 0) where T : class, new()
    {
        // Get local timezone offset
        var localOffset = TimeZoneInfo.Local.GetUtcOffset(DateTime.UtcNow).Hours;
        
        // Convert all DateTime properties from source timezone to local timezone
        return entity.ChangeTimeZoneAllProperty(sourceTimezoneOffset, localOffset);
    }
    
    public List<T> ConvertAllToUtc<T>(List<T> entities) where T : class, new()
    {
        // Convert all DateTime properties in all entities to UTC
        return entities.ChangeTimeZoneAllProperties(null, 0).ToList();
    }
    
    public bool IsDateRangeValid<T>(T entity) where T : class
    {
        // Check if entity has StartDate and EndDate properties
        var properties = typeof(T).GetProperties();
        var startDateProp = properties.FirstOrDefault(p => p.Name == "StartDate");
        var endDateProp = properties.FirstOrDefault(p => p.Name == "EndDate");
        
        if (startDateProp == null || endDateProp == null)
        {
            return false;
        }
        
        // Get property values
        var startDate = startDateProp.GetValue(entity) as DateTime?;
        var endDate = endDateProp.GetValue(entity) as DateTime?;
        
        // Check if both dates are set and start date is before end date
        return startDate.HasValue && endDate.HasValue && startDate.Value < endDate.Value;
    }
}
```

### Object Cloning

```csharp
public class ObjectCloner
{
    public T CreateCopy<T>(T original) where T : new()
    {
        if (original.IsNull())
        {
            return new T();
        }
        
        return original.Copy();
    }
    
    public List<T> CreateCopies<T>(List<T> originals) where T : new()
    {
        if (originals.IsNullEmpty())
        {
            return [];
        }
        
        return originals.Select(item => item.Copy()).ToList();
    }
    
    public T CreateModifiedCopy<T>(T original, Action<T> modifier) where T : new()
    {
        if (original.IsNull())
        {
            return new T();
        }
        
        var copy = original.Copy();

        modifier(copy);

        return copy;
    }
}
```

### Default Value Detection

```csharp
public class DefaultValueDetector
{
    public bool HasOnlyDefaultValues<T>(T obj) where T : class
    {
        return obj.IsNull() || obj.AllPropertiesDefault();
    }
    
    public bool HasAnyDefaultValues<T>(T obj, params string[] propertyNames) where T : class
    {
        return obj.IsNull() || obj.AnyPropertiesDefault(propertyNames);
    }
    
    public List<string> GetPropertiesWithDefaultValues<T>(T obj) where T : class
    {
        if (obj.IsNull())
        {
            return [];
        }
        
        var result = new List<string>();
        var properties = typeof(T).GetProperties();
        
        foreach (var property in properties)
        {
            var value = property.GetValue(obj);
            var defaultValue = property.PropertyType.IsValueType ? 
                Activator.CreateInstance(property.PropertyType) : 
                null;
                
            if (Equals(value, defaultValue))
            {
                result.Add(property.Name);
            }
        }
        
        return result;
    }
}
```


## Implementation Notes

- All methods handle null values gracefully, typically returning `false` for validation methods when the input is null
- The component uses reflection to access object properties, with results cached for better performance
- Collection methods have overloads for both `IEnumerable<T>` and array parameters
- Property validation methods can check all properties or a specific subset of properties
- The `ChangeTimeZoneAllProperty` method recursively processes nested objects and collections
- For large collections (over 1000 items), parallel processing is used for better performance
- The `Copy` method creates a shallow copy of an object, copying only the property values, not the referenced objects
