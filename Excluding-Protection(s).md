Add [Obfuscation] attribute
```cs
[assembly: Obfuscation(Feature = "Name")] // Ignoring whole assembly
namespace Project
{
}

[Obfuscation(Feature = "Name")] // Adding ObfuscationAttribute once is enough to ignore members
public class Class
{
    [Obfuscation(Feature = "Name")]
    [Obfuscation(Feature = "Name1")]
    string Text2;

    // There is no need to add obfuscation attribute to ctor or cctor
    public Class()
    {
    }
    // There is no need to add obfuscation attribute to ctor or cctor
    static Class()
    {
    }
    
    [Obfuscation(Feature = "Name")]
    string Text1 { get; }

    [Obfuscation(Feature = "Name")]
    void Method()
    {
    }

    [Obfuscation(Feature = "Name")]
    delegate void MethodDelegate(object obj);

    [Obfuscation(Feature = "Name")]
    event Action OnMagicHappens;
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
```