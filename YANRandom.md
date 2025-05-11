### YANRandom Component

The `YANRandom` component is part of the YANLib library, providing a comprehensive set of utilities for generating random values of various types in .NET applications.


## Overview

YANRandom offers both extension methods for the standard `Random` class and static methods for generating random values of different types. It supports generating single random values, collections of random values, and handles nullable types seamlessly. The component provides a consistent API for working with random data across various data types.


## Key Features

### Random Value Generation

Generate random values of various types:

```csharp
// Using static methods
int randomInt = YANRandom.GenerateRandom<int>();
double randomDouble = YANRandom.GenerateRandom<double>(-100.5, 100.5);
DateTime randomDate = YANRandom.GenerateRandom<DateTime>();
string randomString = YANRandom.GenerateRandom<string>();
bool randomBool = YANRandom.GenerateRandom<bool>();

// Using Random extensions
var random = new Random();
int randomInt = random.NextInt();
double randomDouble = random.NextDouble(-100.5, 100.5);
DateTime randomDate = random.NextDateTime();
string randomString = random.NextString();
bool randomBool = random.NextBool();
```

### Random Collection Generation

Generate collections of random values:

```csharp
// Generate a collection of 10 random integers
IEnumerable<int> randomInts = YANRandom.GenerateRandoms<int>(size: 10);

// Generate a collection of 10 random doubles between -100.5 and 100.5
IEnumerable<double> randomDoubles = YANRandom.GenerateRandoms<double>(-100.5, 100.5, 10);

// Generate a collection of 10 random DateTime values
IEnumerable<DateTime> randomDates = YANRandom.GenerateRandoms<DateTime>(size: 10);

// Generate a collection of random values from an existing collection
var sourceCollection = new[] { 1, 2, 3, 4, 5 };
IEnumerable<int> randomValues = sourceCollection.GenerateRandoms(size: 10);

// Generate a collection of unique random values (no duplicates)
IEnumerable<int> uniqueRandomValues = sourceCollection.GenerateRandoms(size: 5, allowDuplicates: false);
```

### Support for Nullable Types

Generate random nullable values:

```csharp
// Generate a random nullable int (always returns a non-null value)
int? randomNullableInt = YANRandom.GenerateRandom<int?>();

// Generate a random nullable DateTime (always returns a non-null value)
DateTime? randomNullableDate = YANRandom.GenerateRandom<DateTime?>();

// Generate a collection of random nullable values
IEnumerable<int?> randomNullableInts = YANRandom.GenerateRandoms<int?>(10);
```

### Support for Various Numeric Types

Generate random values for all numeric types:

```csharp
// Byte
byte randomByte = random.NextByte();
byte randomByteInRange = random.NextByte(10, 100);

// SByte
sbyte randomSByte = random.NextSbyte();
sbyte randomSByteInRange = random.NextSbyte(-50, 50);

// Short
short randomShort = random.NextShort();
short randomShortInRange = random.NextShort(-1000, 1000);

// UShort
ushort randomUShort = random.NextUshort();
ushort randomUShortInRange = random.NextUshort(1000, 5000);

// Int
int randomInt = random.NextInt();
int randomIntInRange = random.NextInt(-10000, 10000);

// UInt
uint randomUInt = random.NextUint();
uint randomUIntInRange = random.NextUint(10000, 50000);

// Long
long randomLong = random.NextLong();
long randomLongInRange = random.NextLong(-1000000, 1000000);

// ULong
ulong randomULong = random.NextUlong();
ulong randomULongInRange = random.NextUlong(1000000, 5000000);

// NInt (native int)
nint randomNInt = random.NextNint();
nint randomNIntInRange = random.NextNint(-10000, 10000);

// NUInt (native unsigned int)
nuint randomNUInt = random.NextNuint();
nuint randomNUIntInRange = random.NextNuint(10000, 50000);

// Float
float randomFloat = random.NextSingle();
float randomFloatInRange = random.NextSingle(-100.5f, 100.5f);

// Double
double randomDouble = random.NextDouble();
double randomDoubleInRange = random.NextDouble(-100.5, 100.5);

// Decimal
decimal randomDecimal = random.NextDecimal();
decimal randomDecimalInRange = random.NextDecimal(-100m, 100m);
```

### Random Selection from Collections

Select random values from existing collections:

```csharp
// Select a random value from a collection
var collection = new[] { 1, 2, 3, 4, 5 };
int randomValue = collection.GenerateRandom();

// Select a random value from a params array
int randomValue = YANRandom.GenerateRandom(1, 2, 3, 4, 5);

// Select a random value from a collection of objects, converting to the specified type
var objectCollection = new object[] { "1", 2, "3.5", 4 };
int randomInt = objectCollection.GenerateRandom<int>();
double randomDouble = objectCollection.GenerateRandom<double>();

// Select a random value from a params array of objects
int randomInt = YANRandom.GenerateRandom<int>("1", 2, "3", 4);
```

### Generate Random Collections from Object Collections

Generate collections of random values from collections of objects:

```csharp
// Generate a collection of random integers from a collection of objects
var objectCollection = new object[] { "1", 2, "3.5", 4, "five" };
IEnumerable<int> randomInts = objectCollection.GenerateRandoms<int>(size: 10);
// Result might be: [1, 2, 3, 4, 0, 1, 3, 2, 4, 1]

// Generate a collection of unique random values from a collection of objects
IEnumerable<int> uniqueRandomInts = objectCollection.GenerateRandoms<int>(size: 5, allowDuplicates: false);
// Result might be: [1, 2, 3, 4, 0]

// Generate a collection of random DateTime values from a collection of date strings
var dateCollection = new object[] { "2023-01-01", "2023-02-01", "2023-03-01" };
IEnumerable<DateTime> randomDates = dateCollection.GenerateRandoms<DateTime>(size: 5);
```

### Parallel Processing for Large Collections

Automatically uses parallel processing for generating large collections of random values:

```csharp
// Generate a large collection of random integers (uses parallel processing)
IEnumerable<int> manyRandomInts = YANRandom.GenerateRandoms<int>(size: 2000);

// Generate a large collection of random values from a large source collection
var largeCollection = Enumerable.Range(1, 1000).ToArray();
IEnumerable<int> manyRandomValues = largeCollection.GenerateRandoms(size: 2000);
```


## Usage Examples

### Basic Random Value Generation

```csharp
// Create a random instance
var random = new Random();

// Generate random values of different types
int randomInt = random.NextInt(-100, 100);
double randomDouble = random.NextDouble(0, 1);

DateTime randomDate = random.NextDateTime(
    new DateTime(2000, 1, 1),
    new DateTime(2023, 12, 31)
);

bool randomBool = random.NextBool();
string randomString = random.NextString(10); // 10-character random string
```

### Using Static Methods

```csharp
// Generate random values using static methods
int randomInt = YANRandom.GenerateRandom<int>();
double randomDouble = YANRandom.GenerateRandom<double>(0, 100);
DateTime randomDate = YANRandom.GenerateRandom<DateTime>();
string randomString = YANRandom.GenerateRandom<string>();
```

### Generating Test Data

```csharp
public class TestDataGenerator
{
    public List<User> GenerateUsers(int count)
    {
        return YANRandom.GenerateRandoms<int>(size: count)
            .Select(i => new User
            {
                Id = i,
                Name = YANRandom.GenerateRandom<string>(),
                Age = YANRandom.GenerateRandom<int>(18, 80),
                RegistrationDate = YANRandom.GenerateRandom<DateTime>(
                    new DateTime(2020, 1, 1),
                    DateTime.Now
                ),
                IsActive = YANRandom.GenerateRandom<bool>()
            })
            .ToList();
    }
}

public class User
{
    public int Id { get; set; }

    public string Name { get; set; }

    public int Age { get; set; }

    public DateTime RegistrationDate { get; set; }

    public bool IsActive { get; set; }
}
```

### Random Data for Unit Tests

```csharp
[Fact]
public void CalculateDiscount_WithValidInput_ReturnsCorrectDiscount()
{
    // Arrange
    var price = YANRandom.GenerateRandom<decimal>(100, 1000);
    var discountPercentage = YANRandom.GenerateRandom<decimal>(5, 50);
    var expectedDiscount = price * (discountPercentage / 100);
    
    // Act
    var actualDiscount = DiscountCalculator.CalculateDiscount(price, discountPercentage);
    
    // Assert
    Assert.Equal(expectedDiscount, actualDiscount, 2); // Compare with precision of 2 decimal places
}
```

### Generating Random Collections

```csharp
public class ProductGenerator
{
    public List<Product> GenerateRandomProducts(int count)
    {
        var categories = new[] { "Electronics", "Clothing", "Books", "Home", "Sports" };
        
        return YANRandom.GenerateRandoms<int>(size: count)
            .Select(i => new Product
            {
                Id = i,
                Name = $"Product-{YANRandom.GenerateRandom<string>()}",
                Price = YANRandom.GenerateRandom<decimal>(10, 1000),
                Category = categories.GenerateRandom(),
                IsInStock = YANRandom.GenerateRandom<bool>()
            })
            .ToList();
    }
    
    public List<Product> GenerateRandomProductsFromData(List<ProductData> productData, int count)
    {
        // Generate random products from existing data
        return productData
            .GenerateRandoms(size: count)
            .Select(data => new Product
            {
                Id = data.Id,
                Name = data.Name,
                Price = data.BasePrice * YANRandom.GenerateRandom<decimal>(0.8m, 1.2m), // Random price variation
                Category = data.Category,
                IsInStock = YANRandom.GenerateRandom<bool>()
            })
            .ToList();
    }
}

public class Product
{
    public int Id { get; set; }

    public string Name { get; set; }

    public decimal Price { get; set; }

    public string Category { get; set; }

    public bool IsInStock { get; set; }
}

public class ProductData
{
    public int Id { get; set; }

    public string Name { get; set; }

    public decimal BasePrice { get; set; }

    public string Category { get; set; }
}
```

### Random Date Generation

```csharp
public class DateRangeGenerator
{
    public (DateTime Start, DateTime End) GenerateRandomDateRange(int maxDaysBetween)
    {
        var start = YANRandom.GenerateRandom<DateTime>(
            DateTime.Now.AddYears(-1),
            DateTime.Now
        );
        
        var end = YANRandom.GenerateRandom<DateTime>(
            start,
            start.AddDays(maxDaysBetween)
        );
        
        return (start, end);
    }
}
```

### Performance Testing with Random Data

```csharp
public class PerformanceTester
{
    public TimeSpan MeasureProcessingTime(int dataSize)
    {
        // Generate a large collection of random data
        var data = YANRandom.GenerateRandoms<double>(size: dataSize).ToList();
        var stopwatch = Stopwatch.StartNew();
        
        // Process the data
        var result = data.Select(x => Math.Pow(x, 2)).Sum();
        
        stopwatch.Stop();

        return stopwatch.Elapsed;
    }
}
```

### Random String Generation

```csharp
public class PasswordGenerator
{
    public string GenerateRandomPassword(int length)
    {
        var random = new Random();
        
        return new string(Enumerable.Range(0, length)
            .Select(_ => random.NextChar())
            .ToArray());
    }
}
```

### Working with Object Collections

```csharp
public class DataConverter
{
    public List<int> ConvertAndRandomize(List<object> mixedData, int resultSize)
    {
        // Convert a collection of mixed objects to integers and generate a random collection
        return mixedData.GenerateRandoms<int>(size: resultSize).ToList();
    }
    
    public List<T> ConvertAndRandomizeUnique<T>(List<object> mixedData) where T : unmanaged
    {
        // Convert a collection of mixed objects to type T and generate a unique random collection
        int size = mixedData.Count;
        return mixedData.GenerateRandoms<T>(size: size, allowDuplicates: false).ToList();
    }
}
```

### Generating Test Scenarios

```csharp
public class TestScenarioGenerator
{
    public List<OrderScenario> GenerateOrderScenarios(int count)
    {
        var paymentMethods = new object[] { "Credit Card", "PayPal", "Bank Transfer", "Cash" };
        var shippingMethods = new object[] { "Standard", "Express", "Next Day", "Pickup" };
        var discountCodes = new object[] { "SUMMER10", "WELCOME20", null, "FLASH50" };
        
        return Enumerable.Range(1, count)
            .Select(_ => new OrderScenario
            {
                OrderAmount = YANRandom.GenerateRandom<decimal>(10, 1000),
                PaymentMethod = paymentMethods.GenerateRandom<string>(),
                ShippingMethod = shippingMethods.GenerateRandom<string>(),
                DiscountCode = discountCodes.GenerateRandom<string>(),
                IsExpressCheckout = YANRandom.GenerateRandom<bool>()
            })
            .ToList();
    }
}

public class OrderScenario
{
    public decimal OrderAmount { get; set; }

    public string PaymentMethod { get; set; }

    public string ShippingMethod { get; set; }

    public string DiscountCode { get; set; }

    public bool IsExpressCheckout { get; set; }
}
```


## Implementation Notes

- All methods handle edge cases gracefully (e.g., min > max returns default value)
- The component uses parallel processing for generating large collections of random values (size >= 1000)
- String generation produces lowercase letters by default
- DateTime generation ensures values are within the valid DateTime range
- All methods are thread-safe when used with separate Random instances
- When generating random values from object collections, the objects are first parsed to the specified type
- When generating collections with `allowDuplicates: false`, the result size is limited to the number of unique values in the source collection
- Nullable type generation always returns non-null values
- For collections of nullable types, the values are always non-null
