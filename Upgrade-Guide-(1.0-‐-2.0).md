This guide covers the process of upgrading from version 1.0 of the asset to 2.0, and also lists all breaking changes that would need to be addressed to update an existing project. Version 2.0 was redesigned from the ground up so that new features and improvements can be added without being limited by backwards compatibility. The goal was to keep the usage and public API as similar as possible to version 1.0, but also not be bound by limitations so some breaking changes were inevitable.

# Installation
Firstly if you are installing Roslyn C# 2.0 as an upgrade into an existing project that already uses version 1.0, you will be required to perform a clean install to remove any assets that were part of v1.0, since there could be conflicts if both versions are installed together:
1. First before making any changes to the project, ensure you have created a backup or are using source control as a precaution just incase any part of the upgrade process goes wrong. 
2. Next you should delete version 1.0 from your project. To do this simply locate the root `RoslynCSharp` folder in the project window and delete including all sub folders and assets.
3. Next you need to make sure that your project is using a compatible Unity version, and if not you should upgrade the project if possible. Roslyn C# targets unity 6.0.0 and onwards by default. Note - Roslyn C# 2.0 may unofficially support older Unity versions without issue, in which case you would need a separate Unity 6 project to download the asset using manager, and can then export and import into you actual project as a Unity project. 
4. Next you can install Roslyn C# 2.0 from package manager as you would do for any other asset. The core asset does not have any external dependencies on it's own, however it is worth noting that the demo scenes use IextMeshPro, UGUI and Universal Render Pipeline.
5. All done! You should now have version 2.0 installed in your project. You can try running the included demo scenes to confirm that everything is working ok, or if you are seeing compile errors due to the upgrade, check out the next section to address the changes to the API between versions.

# API Changes
This section will cover any public API that has changed between versions 1.0 and 2.0. Note that this will not cover any new API's that were added, as those will be showcased in separate code samples.

### Initialize Script Domain
The way you create an instance of a script domain has changed. Previously a static helper method was used and a name was required, now it is possible to just use the constructor. Functionally a script domain still represents the same thing and usually you will create 1 per game session for normal use cases:  
```cs
// Version 1.0
ScriptDomain domain = ScriptDomain.CreateDomain("Example");

// Version 2.0
ScriptDomain domain = new ScriptDomain();
```

### Compile
All compile methods used for compiling but not loading code have changed slightly. Both the name and optional parameter have changed for version 2.0, but otherwise remain the same functionality as the name suggests. As you can see here the name is shortened and the optional parameter has changed for v2.0 to allow a more detailed compilation request to be created:
```cs
// Version 1.0
domain.CompileFromSource(string, IMetadataReferenceProvider[] = null)

// Version 2.0
domain.CompileSource(string, CompileOptions = null)
```
_The same applies for all other `Compile...` type methods such as `CompileFile`, `CompileSyntaxTree`, as well as plurals `CompileSource(s)` etc. Also the same goes for async variants_


### Compile And Load
Similar to the `Compile` methods, compile and load methods and variants have been changed in a similar way, but the names are the same as v1.0 this time as shortening was not required. Note though that the order of parameters was changed for version 2.0, since a user is more likely to provide custom compile options than the security mode:
```cs
// Version 1.0
domain.CompileAndLoadSource(string, ScriptSecurityMode, IMetadataReferenceProvider[] = null)

// Version 2.0
domain.CompileAndLoadSource(string, CompileOptions = null, ScriptSecurityMode = 0)
```
_The same applies for all other `CompileAndLoad...` type methods such as `CompileAndLoadFile`, `CompileAndLoadSyntaxTree`, as well as plurals `CompileAndLoadSource(s)` etc. Also the same goes for async variants_


### Async Compilation
All async compile methods have been changed for version 2.0 to return either a `CompileAsync` or `CompileAsync<T>` object. Each async object now provides access to the compile report containing any errors or messages, and also provides access to the script security mode in the case of `CompileAndLoad...` methods:
```cs
// Version 1.0
AsyncCompileOperation request = domain.CompileSource(...);

// Version 2.0
CompileAsync request = domain.CompileSource(...);
```

For version 2.0 the `CompileAsync` object can be awaited in a coroutine as normal, but now also adds support for the C# async/await pattern as shown:
```cs
// Create async compile
CompileAsync request = domain.CompileSource(...);

// C# async await on the .Task property
await request.Task;

// For compile and load type methods we can also await for a result
CompileAsync<ScriptAssembly> request = domain.CompileAndLoadSource(...);

// We can wait for completion and get the assembly
ScriptAssembly asm = await request.Task;
```