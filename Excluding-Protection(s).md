```cs
using System;
using System.Xml.Serialization;
using System.Runtime.CompilerServices;
using Newtonsoft.Json;

[assembly: Obfuscation(Feature = "Name")] // Ignoring whole assembly or in the AssemblyInfo.cs (sometimes it would not exist in your project)
namespace Project
{
}

// Enough to add attribute to whole class type to ignore obfuscation of concrete protection
[Obfuscation(Feature = "Renamer")] // Add this attribute to ignore renaming of method
class MyClass
{
    [MethodImpl(MethodImplOptions.NoInlining)] // Add this attribute to ignore renaming of method
    void MyMethod()
    {
        // potential critical code used to be here
    }

    // Add this attribute to ignore renaming of method
    [Obfuscation(Feature = "Renamer")]  // This attribute is won`t work in this case, because 'MyClass' has attribute with the same feature and `ApplyToMembers` set to true
    [Obfuscation(Feature = "CallToCalli")] 
    void MyAnotherMethod()
    {
        // potential critical code used to be here
    }
}

// Obfuscation will be still applied to the inherted type
[Obfuscation(Feature = "Name")] // Adding ObfuscationAttribute once is enough to ignore members
public interface IInterface
{
    string Text { get; }

    [Obfuscation(Feature = "Name")]
    Task DoSomethingAsync();
}

// IInterface obfuscation attribute doesn`t work in implementation
[Obfuscation(Feature = "Name")] // Adding ObfuscationAttribute once is enough to ignore members
public class InterfaceImplementation : IInterface
{
    public string Text { get; }

    [Obfuscation(Feature = "Name")]
    public Task DoSomethingAsync()
    {
        return Task.CompletedTask;
    }
}


[Serializable] // Marking as serializable attribute is enough to ignore everything in this model
class ProductModel
{
    [XmlAttribute("Product Name")] // Marking as Xml attribute
    string Name { get; set; }
    [JsonProperty("Product Description")] // Or marking as Json Property
    string Description { get; set; }
    [XmlAttribute("Product Price")]
    double Price { get; set; }
}

```