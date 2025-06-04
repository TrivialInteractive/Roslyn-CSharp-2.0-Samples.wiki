Here are some frequently asked questions about Roslyn C# 2.0.  
Don't see the question you would like answered? No problem, just contact us or open an issue to have your questions answered and added here if suitable.

<details>
<summary>
<b>Which platforms are supported?</b>
</summary>

Any platform using the Mono backend is supported out of the box, however IL2CPP platforms can be supported in addition using dotnow interpreter (Free MIT) 
</details>

<details>
<summary>
<b>Which Unity versions are supported?</b>
</summary>

The asset was redesigned from the ground up targeting Unity 6.0.0 an onwards. With that said I don't think there is anything significant preventing importing into older projects, and will likely work without issue at least for 2022/2023 I would think.
</details>

<details>
<summary>
<b>What happens to version 1.0?</b>
</summary>

It will remain available on the asset store for long term support, but will not receive any new features or updates except for bug fixes.
</details>

<details>
<summary>
<b>Can I compile scripts together?</b>
</summary>

Yes there are compile methods available for compiling individual files or sources, as well as batches of files or sources which will then be able to access each other, as if they were part of the same C# project. Additionally there is support for compiling whole directories and also .csproj files to make things easier.
</details>

<details>
<summary>
<b>Which C# language features are available?</b>
</summary>

You can use the latest C# language features (C# 13 at time of release) in your compiled code, and we will aim to update the compiler binaries regularly to maintain that. If you notice that we are behind the curve at any time, feel free to contact us to request an update, or it can also be done manually by updating the `Microsoft.CodeAnalysis` binaries for advanced users.
</details>

<details>
<summary>
<b>Does it work on IL2CPP?</b>
</summary>

As the asset comes from the store, it only supports compiling and executing code on Mono platforms, however it can compile but not load code on any platform if you just need to produce assemblies or check for correct syntax of a source file for example.
With that said it is indeed possible to compile and execute code on IL2CPP platforms including WebGL by installing the free [dotnow](https://github.com/scottyboy805/dotnow-interpreter) add on. Simply install dotnow into the same project and enable the dotnow integrations by following [this guide](https://github.com/scottyboy805/dotnow-interpreter/wiki/Roslyn-C%23-2.0-Integration). After that you will be able to compile and execute C# code on any platform (With some limitations - see dotnow for more info).
</details>

<details>
<summary>
<b>What is dotnow?</b>
</summary>

[dotnow](https://github.com/scottyboy805/dotnow-interpreter) is a separate project created solely for emulating the CLR (C#/Mono runtime) and executing CIL bytecode (Compiled C#) on IL2CPP platforms. dotnow itself is written purely in C# so can run on any Unity platform, and it implements the specification to load and execute CIL instructions in software. Using dotnow combined with Roslyn C#, it is possible to compile, load and execute arbitrary C# code on IL2CPP platforms such as WebGL, with a few limitations.
</details>

<details>
<summary>
<b>Can I reference game code from compiled code?</b>
</summary>
Yes you certainly can! You will just need to add a compiler reference to `Assembly-CSharp` (Or a custom assembly name if you are suing assembly definitions) and then you will be able to use any public type or member defined in the game from compiled code. Check out the [assembly referencing samples](https://github.com/TrivialInteractive/Roslyn-CSharp-2.0-Samples/blob/main/Samples/Code%20Examples/04%20Referencing/Ex02_ReferenceCompiledCode.md) for more info.
</details>

<details>
<summary>
<b>Does the compiled code run slowly?</b>
</summary>
Certainly not! When using the Mono backend in your game, compiled code will execute at the same speed as game code thanks to JIT. 
If you are using IL2CPP with dotnow however, then in that case yes there will be a significant slow down, since the bytecode instructions are being emulated in software (In the same way that game console emulators are much slower than original hardware).
</details>

<details>
<summary>
<b>Are AppDomains supported?</b>
</summary>

Unfortunately not. After extensive testing we have not been able to get separate app domains working in Unity, and now for .Net Standard there is even less chance since Remoting functionality for communication between domains was removed from the runtime. Hopefully if Unity can switch to .Net 9 or similar version then we can reinvestigate the possibilities using AssemblyLoadContext.
</details>

<details>
<summary>
<b>Is it safe to run C# code in game?</b>
</summary>

In most cases when using Roslyn C# 2.0 to compile C# source code, you will likely know where the code is coming from. For example if you are creating a programming based game, then it is safe to assume that the user will be inputting the source code so can be considered safe.  

If however the source code is coming from an external source in the case of modding for example, then there is indeed concerns over security as that code would have the same privileges as the host game to access and modify the users device and network. In that regard it is possible for a modder to write malicious code which is then distributed to players.

Roslyn C# aims to overcome this security issue as much as possible by implementing static and execution based code security checks when loading and executing C# source code. The static analysis will evaluate the metadata and bytecode of a compiled assembly before loading it for execution, and allows the user to setup restrictions over which API's can be used or not. Any blacklisted API will immediately throw up a detailed code security error and the code will not be allowed to execute. 
Execution security checks go a step further and inject safety checks into looping constructs so that long or infinite loops in compiled code can be forcefully aborted after a preset time or number of iterations, and that way the external code is not able to crash or freeze the host game. Such execution security aborts can be detected by the host code so that necessary action can be taken if required (No longer allow the code to run anymore for example).

With these systems in place, we hope that Roslyn C# will provide peace of mind in 99% of cases, but of course there are always inherent security concerns with executing code originating from another device in the case of modding, and it is best to make your players aware of this in addition.
</details>

<details>
<summary>
<b>How can I contact support?</b>
</summary>

You can use any of the following contact methods, whichever is most suitable to you:  
[Forum](https://discussions.unity.com/t/coming-soon-roslyn-c-2-0-next-generation-c-runtime-compiler/1629815) | [Discord](https://discord.gg/sHREXjmwa2) | [Support](https://trivialinteractive.co.uk/support.html) | [Issues With Samples](https://github.com/TrivialInteractive/Roslyn-CSharp-2.0-Samples/issues)
</details>