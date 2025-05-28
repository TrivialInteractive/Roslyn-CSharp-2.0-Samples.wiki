* **What platforms are supported?**  
Any platform using the Mono backend is supported out of the box, however IL2CPP platforms can be supported in addition using dotnow interpreter (Free MIT) 

* **Which Unity versions are supported?**  
The asset was redesigned from the ground up targeting Unity 6.0.0 an onwards. With that said I don't think there is anything significant preventing importing into older projects, and will likely work without issue at least for 2022/2023 I would think.

* **What happens to version 1.0?**  
It will remain available on the asset store for long term support, but will not receive any new features or updates except for bug fixes.

* **What is dotnow?**  
dotnow is a separate project created solely for emulating the CLR (C#/Mono runtime) and executing CIL bytecode (Compiled C#) on IL2CPP platforms. dotnow itself is written purely in C# so can run on any Unity platform, and it implements the specification to load and execute CIL instructions in software. Using dotnow combined with Roslyn C#, it is possible to compile, load and execute arbitrary C# code on IL2CPP platforms such as WebGL, with a few limitations.

* **Can I reference game code from compiled code?**  
Yes you certainly can! You will just need to add a compiler reference to `Assembly-CSharp` (Or a custom assembly name if you are suing assembly definitions) and then you will be able to use any public type or member defined in the game from compiled code. Check out the [assembly referencing samples](https://github.com/TrivialInteractive/Roslyn-CSharp-2.0-Samples/blob/main/Samples/Code%20Examples/04%20Referencing/Ex02_ReferenceCompiledCode.md) for more info.

* **Are AppDomains supported?**
Unfortunately not. After extensive testing we have not been able to get separate app domains working in Unity, and now for .Net Standard there is even less chance since Remoting functionality for communication between domains was removed from the runtime. Hopefully if Unity can switch to .Net 9 or similar version then we can reinvestigate the possibilities using AssemblyLoadContext.