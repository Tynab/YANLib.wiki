### YANText Component

The `YANText` component is part of the YANLib library, providing a comprehensive set of utilities for text manipulation, character operations, and string validation in .NET applications.


## Overview

YANText offers a rich set of extension methods for working with text data, including string validation, case conversion, character type checking, and text formatting. It provides a fluent API for both individual strings and collections of strings, with special handling for null values and empty strings.


## Key Features

### String Validation

Check if strings are null, empty, or contain only whitespace:

```csharp
// Check if a string is null or empty
string? text = null;
bool isNullEmpty = text.IsNullEmpty(); // Returns true

// Check if a string is not null and not empty
string text2 = "Hello";
bool isNotNullEmpty = text2.IsNotNullEmpty(); // Returns true

// Check if a string is null, empty, or whitespace
string text3 = "   ";
bool isNullWhiteSpace = text3.IsNullWhiteSpace(); // Returns true

// Check if a string is not null, not empty, and not whitespace
string text4 = "Hello";
bool isNotNullWhiteSpace = text4.IsNotNullWhiteSpace(); // Returns true
```

### Case Conversion

Convert strings to different cases:

```csharp
// Convert to lowercase
string text = "HELLO WORLD";
string lower = text.Lower(); // Returns "hello world"

// Convert to uppercase
string text2 = "hello world";
string upper = text2.Upper(); // Returns "HELLO WORLD"

// Convert to title case
string text3 = "hello world";
string title = text3.Title(); // Returns "Hello World"

// Capitalize the first letter
string text4 = "hello world";
string capitalized = text4.Capitalize(); // Returns "Hello world"
```

### Character Type Checking

Check character types and properties:

```csharp
// Check if a character is alphabetic
char c = 'A';
bool isAlphabetic = c.IsAlphabetic(); // Returns true

// Check if a character is numeric
char c2 = '5';
bool isNumber = c2.IsNumber(); // Returns true

// Check if a character is alphanumeric
char c3 = 'A';
bool isAlphanumeric = c3.IsAlphanumeric(); // Returns true

// Check if a character is punctuation
char c4 = '.';
bool isPunctuation = c4.IsPunctuation(); // Returns true

// Check if a character is whitespace
char c5 = ' ';
bool isWhiteSpace = c5.IsWhiteSpace(); // Returns true
```

### Text Formatting

Format and clean text:

```csharp
// Clean extra whitespace
string text = "  hello   world  ";
string cleaned = text.CleanSpace(); // Returns "hello world"

// Format a name
string name = "john.doe";
string formatted = name.FormatName(); // Returns "John Doe"

// Filter to keep only alphabetic characters
string text2 = "abc123!@#";
string alphabetic = text2.FilterAlphabetic(); // Returns "abc"

// Filter to keep only numeric characters
string text3 = "abc123!@#";
string numeric = text3.FilterNumber(); // Returns "123"

// Filter to keep only alphanumeric characters
string text4 = "abc123!@#";
string alphanumeric = text4.FilterAlphanumeric(); // Returns "abc123"
```

### Collection Operations

Work with collections of strings or characters:

```csharp
// Check if all strings in a collection are null or empty
IEnumerable<string?> strings = [null, "", "hello"];
bool allNullEmpty = strings.AllNullEmpty(); // Returns false

// Check if any string in a collection is null or empty
bool anyNullEmpty = strings.AnyNullEmpty(); // Returns true

// Convert all strings in a collection to lowercase
List<string> texts = ["HELLO", "WORLD"];
texts.Lower(); // Modifies the list in-place to ["hello", "world"]

// Get a new collection with all strings converted to uppercase
IEnumerable<string> upperTexts = texts.Uppers(); // Returns ["HELLO", "WORLD"]

// Format all strings in a collection as names
List<string> names = ["john.doe", "jane.smith"];
names.FormatName(); // Modifies the list in-place to ["John Doe", "Jane Smith"]
```

### Character Comparison

Compare characters with case insensitivity:

```csharp
// Check if two characters are equal, ignoring case
char a = 'a';
char b = 'A';
bool areEqual = a.EqualsIgnoreCase(b); // Returns true

// Check if two characters are not equal, ignoring case
char c = 'a';
char d = 'b';
bool areNotEqual = c.NotEqualsIgnoreCase(d); // Returns true

// Check if all characters in a collection are equal, ignoring case
IEnumerable<char> chars = ['a', 'A', 'a'];
bool allEqual = chars.AllEqualsIgnoreCase(); // Returns true
```


## Usage Examples

### Text Validation and Cleaning

```csharp
public class TextValidator
{
    public bool IsValidInput(string? input)
    {
        // Check if input is not null, not empty, and not just whitespace
        if (input.IsNullWhiteSpace())
        {
            return false;
        }
        
        // Clean extra whitespace
        var cleaned = input.CleanSpace();
        
        // Check minimum length after cleaning
        if (cleaned.Length < 3)
        {
            return false;
        }
        
        // Check if it contains at least one letter
        return cleaned.ToCharArray().AnyAlphabetic();
    }
    
    public string? NormalizeInput(string? input)
    {
        if (input.IsNullWhiteSpace())
        {
            return null;
        }
        
        // Clean whitespace and convert to lowercase
        return input.CleanSpace().Lower();
    }
}
```

### Name Formatting

```csharp
public class NameFormatter
{
    public string? FormatFullName(string? firstName, string? lastName)
    {
        // Check if both names are provided
        if (firstName.IsNullWhiteSpace() || lastName.IsNullWhiteSpace())
        {
            return null;
        }
        
        // Format each name and combine
        var formattedFirst = firstName.FormatName();
        var formattedLast = lastName.FormatName();
        
        return $"{formattedFirst} {formattedLast}";
    }
    
    public List<string> FormatNameList(IEnumerable<string?> names)
    {
        // Filter out null or whitespace names
        var validNames = names.Where(name => name.IsNotNullWhiteSpace()).ToList();
        
        // Format all names
        validNames.FormatName();
        
        return validNames;
    }
    
    public string? ExtractInitials(string? fullName)
    {
        if (fullName.IsNullWhiteSpace())
        {
            return null;
        }
        
        // Clean and split the name
        var parts = fullName.CleanSpace().Split(' ');
        
        // Extract first letter of each part
        var initials = parts
            .Where(part => part.IsNotNullEmpty())
            .Select(part => part[0])
            .ToArray();
        
        // Convert to uppercase and join
        return new string(initials).Upper();
    }
}
```

### Input Filtering

```csharp
public class InputFilter
{
    public string? GetNumericOnly(string? input)
    {
        if (input.IsNullEmpty())
        {
            return input;
        }
        
        return input.FilterNumber();
    }
    
    public string? GetAlphabeticOnly(string? input)
    {
        if (input.IsNullEmpty())
        {
            return input;
        }
        
        return input.FilterAlphabetic();
    }
    
    public string? GetAlphanumericOnly(string? input)
    {
        if (input.IsNullEmpty())
        {
            return input;
        }
        
        return input.FilterAlphanumeric();
    }
    
    public bool IsValidPhoneNumber(string? input)
    {
        if (input.IsNullWhiteSpace())
        {
            return false;
        }
        
        // Extract only numeric characters
        var numeric = input.FilterNumber();
        
        // Check if it has a valid length for a phone number
        return numeric.Length >= 10 && numeric.Length <= 15;
    }
    
    public bool IsValidEmail(string? input)
    {
        if (input.IsNullWhiteSpace())
        {
            return false;
        }
        
        // Basic email validation
        return input.Contains('@') && input.Contains('.');
    }
}
```

### Case Conversion

```csharp
public class TextTransformer
{
    public string? ToTitleCase(string? input)
    {
        if (input.IsNullWhiteSpace())
        {
            return input;
        }
        
        return input.Title();
    }
    
    public string? ToSentenceCase(string? input)
    {
        if (input.IsNullWhiteSpace())
        {
            return input;
        }
        
        // First clean the input
        var cleaned = input.CleanSpace();
        
        // Then capitalize the first letter
        return cleaned.Capitalize();
    }
    
    public List<string> NormalizeList(IEnumerable<string?> inputs)
    {
        // Filter out null or empty strings
        var validInputs = inputs
            .Where(input => input.IsNotNullEmpty())
            .Select(input => input.CleanSpace())
            .ToList();
        
        // Convert all to lowercase
        validInputs.Lower();
        
        return validInputs;
    }
    
    public string? FormatTitle(string? title)
    {
        if (title.IsNullWhiteSpace())
        {
            return null;
        }
        
        // Clean whitespace and convert to title case
        return title.CleanSpace().Title();
    }
}
```

### Character Analysis

```csharp
public class CharacterAnalyzer
{
    public bool ContainsOnlyLetters(string? input)
    {
        if (input.IsNullEmpty())
        {
            return false;
        }
        
        return input.ToCharArray().AllAlphabetic();
    }
    
    public bool ContainsOnlyDigits(string? input)
    {
        if (input.IsNullEmpty())
        {
            return false;
        }
        
        return input.ToCharArray().AllNumber();
    }
    
    public bool ContainsOnlyAlphanumeric(string? input)
    {
        if (input.IsNullEmpty())
        {
            return false;
        }
        
        return input.ToCharArray().AllAlphanumeric();
    }
    
    public bool ContainsPunctuation(string? input)
    {
        if (input.IsNullEmpty())
        {
            return false;
        }
        
        return input.ToCharArray().AnyPunctuation();
    }
    
    public Dictionary<string, int> AnalyzeText(string? input)
    {
        if (input.IsNullWhiteSpace())
        {
            return new Dictionary<string, int>();
        }
        
        var chars = input.ToCharArray();
        
        return new Dictionary<string, int>
        {
            ["Letters"] = chars.Count(c => c.IsAlphabetic()),
            ["Digits"] = chars.Count(c => c.IsNumber()),
            ["Punctuation"] = chars.Count(c => c.IsPunctuation()),
            ["Whitespace"] = chars.Count(c => c.IsWhiteSpace()),
            ["Uppercase"] = chars.Count(c => c.IsUpper()),
            ["Lowercase"] = chars.Count(c => c.IsLower())
        };
    }
}
```

### Collection Processing

```csharp
public class CollectionProcessor
{
    public List<string> FilterValidInputs(IEnumerable<string?> inputs)
    {
        // Keep only non-null, non-whitespace strings
        return inputs
            .Where(input => input.IsNotNullWhiteSpace())
            .Select(input => input.CleanSpace())
            .ToList();
    }
    
    public bool AreAllInputsValid(IEnumerable<string?> inputs)
    {
        // Check if all inputs are not null, not empty, and not whitespace
        return inputs.AllNotNullWhiteSpace();
    }
    
    public bool AreAllInputsEqual(IEnumerable<string?> inputs)
    {
        // Check if all inputs are equal, ignoring case
        return inputs.AllEqualsIgnoreCase();
    }
    
    public List<string> NormalizeNames(IEnumerable<string?> names)
    {
        // Filter out invalid names
        var validNames = names
            .Where(name => name.IsNotNullWhiteSpace())
            .ToList();
        
        // Format all names
        validNames.FormatName();
        
        return validNames;
    }
    
    public List<string> ExtractNumbers(IEnumerable<string?> inputs)
    {
        // Filter out invalid inputs
        var validInputs = inputs
            .Where(input => input.IsNotNullEmpty())
            .ToList();
        
        // Extract only numeric characters from each input
        validInputs.FilterNumber();
        
        // Remove empty results
        return validInputs.Where(input => input.IsNotNullEmpty()).ToList();
    }
}
```


## Implementation Notes

- All methods handle null values gracefully, typically returning `false` for validation methods when the input is null
- String extension methods are designed to be chainable, allowing for fluent API usage
- Collection methods have overloads for both `IEnumerable<T>` and array parameters
- Methods that modify collections in-place are provided for `List<T>` types, while functional variants return new `IEnumerable<T>` instances
- For large collections (over 1000 items), parallel processing is used for better performance
- Case conversion methods respect the current culture by default, with invariant culture variants available
- Character type checking methods use the .NET Framework's built-in Unicode character categories
