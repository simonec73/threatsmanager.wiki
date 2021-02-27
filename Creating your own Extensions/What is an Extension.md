Extensions are modules that extend the interface and behavior of a solution built on Threats Manager Platform.

They are typically built as .NET classes, using a language like C# or Visual Basic .NET. Currently, they are built with .NET Framework 4.7.2 or .NET Core 3.1. 

Extensions implement an interface among those specified in [Extension Types](Extension Types/Types of Extensions.md), and are also decorated with attribute [Extension](https://github.com/simonec73/threatsmanager/blob/master/Sources/ThreatsManager.Interfaces/ExtensionAttribute.cs). For example, consider this extract from the [samples in the repo](https://github.com/simonec73/threatsmanager/blob/master/Samples/SampleExtensions/Actions/ConvertNameToUpperAction.cs).

```c#
[Extension("AEFC2C88-6D98-47BA-9A7E-27C7F5855D0F", "Convert Name to Upper Case Context Aware Action", 100, ExecutionMode.Simplified)]
public class ConvertNameToUpperAction : IIdentityContextAwareAction
{
	[...]
}
```

The Extension attribute requires four different parameters:

- The **ID** of the Extension, typically a Guid as string.
- The **Description** of the Extension.
- The **Priority** of the Extension, where 1 represents the highest priority.
- The minimal **[Execution Mode](Extension Types/The Execution Mode.md)** for the Extension.

For more information on the Extension attribute, please consult the [specific page](Extension Types/The Extension Attribute.md) in the Wiki.

# Extension Containers

It is not enough to implement some classes with the Extension attribute and to implement some interface, to get the Threats Manager Platform to load them and use them. In fact, you need to mark the assembly containing them as Extension library, using the [Extension Container attribute](https://github.com/simonec73/threatsmanager/blob/master/Sources/ThreatsManager.Interfaces/ExtensionsContainerAttribute.cs). Moreover, you need to ensure that the assembly satisfies specific conditions defined as part of the configuration of the Threats Manager Platform Engine.

The Extension Container attribute is used to decorate the Assembly containing the Extensions and to specify the supported versions of Threats Manager Platform. You can find an example of Extension Container attribute in the [SampleExtensions project](https://github.com/simonec73/threatsmanager/blob/master/Samples/SampleExtensions/ExtensionLibrary.cs) and in many other places. Here is an example:

```c#
using ThreatsManager.Interfaces;
[assembly: ExtensionsContainer("1.4.0")]
```

The ExtensionsContainer attribute accepts one or two string parameters. If you specify a single parameter, then it specifies that the Extensions in the container support a specific version of the Engine: in the example above, it is 1.4.0. If you include two parameters, then you express a range of versions. For example, the following code declares support for version 1.4.0 to 1.4.99 included.

```c#
[assembly: ExtensionsContainer("1.4.0", "1.4.99")]
```

> You need to be very careful, if you decide to declare support for a range. Threats Manager Platform is currently under (very) active development, and there is no guarantee that even releases represented by different Build numbers, like 1.4.0 to 1.4.1, will not introduce breaking changes. 
> On the other hand, it is most probable that changes at the level of the minor version, like 1.4.0 to 1.5.0, introduce breaking changes.

The ExtensionsContainerAttribute defines another optional parameter: an integer called **clientId**. This attribute is not really used as of today. It allows to associate the Threats Manager Platform client to a specific ID. If you specify a value and it is greater than 0, then tools like [Threats Manager Studio](https://threatsmanager.com) will not load them. In fact, generic tools can load only Extensions having clientId equal to 0, which is the default value. This functionality allows you to create your own solution built on Threats Manager Platform and then create your own Extensions, ensuring that only your tool will be able to load them.

Please note that the clientId functionality is not a security functionality and could be easily bypassed. If you really want your Extensions not to be used by unauthorized people, take the necessary steps to avoid your Extensions to be overshared. 

# How Extensions are loaded

The Extensions loading process typically happens during the initialization of the Threats Manager Platform Engine. Extensions are typically searched in sub-folder Extensions, under the location of the hosting application, and in other folders to be specified to the Engine.

The Engine identifies the Extension libraries to be loaded applying the following criteria:

- They are .NET Assemblies (with extension .DLL).
- They start with a prefix that is specified to the Engine. All standard Extensions have prefix ThreatsManager. For example, ThreatsManager.Extensions is the main Extension library provided with the Threats Manager Platform.
- Optionally, it may restrict loading to only the Assemblies signed with a specific key. Threats Manager Studio, for instance, by default loads only the Extensions signed with the same key used to sign itself.
- They are decorated with the ExtensionsContainerAttribute, and they declare to support the current version of the Engine.

After having loaded the Extension library, the Engine decides which Extensions to load. In fact, not all the Extensions are necessarily loaded, even if their Assembly is loaded. The Engine uses the following approach to decide which classes defined in the Extension library need to be loaded as Extensions:

- The class must be decorated with the ExtensionAttribute.
- The ExtensionAttribute must have a minimal Execution Mode equal or more restrictive than the current one. For example, if the current mode is Simplified, then classes marked with the Expert or Pioneer Execution Mode will not be loaded, while those marked with Business, Management or Simplified will be loaded.
- The class must implement an interface derived from [IExtension](https://github.com/simonec73/threatsmanager/blob/master/Sources/ThreatsManager.Interfaces/Extensions/IExtension.cs). A list of those interfaces is in [Extension Types](Extension Types/Types of Extensions.md).
- The class must not be explicitly disabled.

After an Extension is loaded, it cannot be unloaded for example as a result of reconfiguring the Engine: you need to restart the host to apply the changes.

# How Extensions are executed

Some Extensions are executed automatically at specific moments, while others are executed as a result of the interaction of the user with the host. For example, [Extension Initializers](Extension Types/Initializers and Finalizers/IExtensionInitializer.md) are automatically executed when the Extension is loaded. On the other hand, [Main Ribbon Extensions](Extension Types/Interface Elements/IMainRibbonExtension.md) define main actions which for instance are surfaced as Ribbon Buttons in Threats Manager Studio.

Other Extensions are executed during specific moments of the lifetime of the Threat Model. For example, [Initializers](Extension Types/Initializers and Finalizers/IInitializer.md) are executed when a new Threat Model is created, while [Post Load Processors](Extension Types/Initializers and Finalizers/IPostLoadProcessor.md) are executed after a Threat Model has been loaded. There is even the possibility to execute an Extension before saving the Threat Model, with [Before Save Processor](Extension Types/Initializers and Finalizers/IBeforeSaveProcessor.md).

For more information, please refer to [Extension Types](Extension Types/Types of Extensions.md).