Parses the string representation of a date and time using the default format. Returns the parsed <see cref="DateTime"/> value, or <see langword="default"/> if the parsing fails.
```c#
// Import
using System.Collections.Generic;
using static System.Guid;
using static YANLib.YANBool;
using static YANLib.YANNum;
using static YANLib.YANText;

// Generate data
private static IEnumerable<string> GenData(byte quantity)
{
    for (var i = 0; i < quantity; i++)
    {
        yield return i % 2 == 0
            ? new JsonTestDto
            {
                Id = NewGuid(),
                Name = $"nguyễn văn {GenerateRandomCharacter()}".ToTitle(),
                Income = GenerateRandomUshort(),
                IsRisk = GenerateRandomBool()
            }.SerializeCamel()
            : new JsonTestDto
            {
                Id = NewGuid(),
                Name = $"đoàn thị {GenerateRandomCharacter()}".ToTitle(),
                Income = GenerateRandomUshort(),
                IsRisk = GenerateRandomBool()
            }.Serialize();
    }
}
```