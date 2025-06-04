## Welcome to the Roslyn-CSharp-2.0-Samples wiki!

Check out the following code samples to get started, or if you are upgrading from v1.x, you may wish to check out the [upgrade guide](https://github.com/TrivialInteractive/Roslyn-CSharp-2.0-Samples/wiki/Upgrade-Guide-(1.0-%E2%80%90-2.0)) to see what has changed between versions.

### 00 - Load assembly
_Shows how to load an existing assembly into a Roslyn C# script domain._
* [Load Assembly](https://github.com/TrivialInteractive/Roslyn-CSharp-2.0-Samples/blob/main/Samples/Code%20Examples/00%20Load%20Assembly/Ex01_LoadAssembly.md)

### 01 - Compile
_The following examples show how to compile various forms of input source code but not execute. This works on all platforms including IL2CPP if you just need to produce assemblies or verify that C# code is valid._
* [Compile Source](https://github.com/TrivialInteractive/Roslyn-CSharp-2.0-Samples/blob/main/Samples/Code%20Examples/01%20Compile/Ex01_CompileSource.md)
* [Compile File](https://github.com/TrivialInteractive/Roslyn-CSharp-2.0-Samples/blob/main/Samples/Code%20Examples/01%20Compile/Ex02_CompileFile.md)
* [Compile Syntax Tree](https://github.com/TrivialInteractive/Roslyn-CSharp-2.0-Samples/blob/main/Samples/Code%20Examples/01%20Compile/Ex03_CompileSyntaxTree.md)
* [Compile C# Project](https://github.com/TrivialInteractive/Roslyn-CSharp-2.0-Samples/blob/main/Samples/Code%20Examples/01%20Compile/Ex04_CompileCSharpProject.md)
* [Compile Folder](https://github.com/TrivialInteractive/Roslyn-CSharp-2.0-Samples/blob/main/Samples/Code%20Examples/01%20Compile/Ex05_CompileFolder.md)
* [Compile Async](https://github.com/TrivialInteractive/Roslyn-CSharp-2.0-Samples/blob/main/Samples/Code%20Examples/01%20Compile/Ex06_CompileAsync.md)
* [Compile Options](https://github.com/TrivialInteractive/Roslyn-CSharp-2.0-Samples/blob/main/Samples/Code%20Examples/01%20Compile/Ex07_CompileOptions.md)

### 02 - Compile And Load
_The following examples show how to compile and load various forms on input source code for execution. This is limited to Mono platforms buy default, but can be supported on any platform if using dotnow. See the dedicated dotnow integration guide for more info.
* [Compile And Load Source](https://github.com/TrivialInteractive/Roslyn-CSharp-2.0-Samples/blob/main/Samples/Code%20Examples/02%20Compile%20And%20Load/Ex01_CompileAndLoadSource.md)
* [Compile And Load File](https://github.com/TrivialInteractive/Roslyn-CSharp-2.0-Samples/blob/main/Samples/Code%20Examples/02%20Compile%20And%20Load/Ex02_CompileAndLoadFile.md)
* [Compile And Load Syntax Tree](https://github.com/TrivialInteractive/Roslyn-CSharp-2.0-Samples/blob/main/Samples/Code%20Examples/02%20Compile%20And%20Load/Ex03_CompileAndLoadSyntaxTree.md)
* [Compile And Load C# Project](https://github.com/TrivialInteractive/Roslyn-CSharp-2.0-Samples/blob/main/Samples/Code%20Examples/02%20Compile%20And%20Load/Ex04_CompileAndLoadCSharpProject.md)
* [Compile And Load Folder](https://github.com/TrivialInteractive/Roslyn-CSharp-2.0-Samples/blob/main/Samples/Code%20Examples/02%20Compile%20And%20Load/Ex05_CompileAndLoadFolder.md)
* [Compile And Load Async](https://github.com/TrivialInteractive/Roslyn-CSharp-2.0-Samples/blob/main/Samples/Code%20Examples/02%20Compile%20And%20Load/Ex06_CompileAndLoadAsync.md)

### 03 - Compile And Load Main
_The following examples show how to compile, load and return the main type defined in compiled code. This is useful if you are just compiling single source inputs that will only have 1 class for example, but is also useful in other cases since by default it will select MonoBehaviour types to be the main type._
* [Compile And Load Main](https://github.com/TrivialInteractive/Roslyn-CSharp-2.0-Samples/blob/main/Samples/Code%20Examples/03%20Compile%20And%20Load%20Main/Ex01_CompileAndLoadMain.md)
* [Main Type Selector](https://github.com/TrivialInteractive/Roslyn-CSharp-2.0-Samples/blob/main/Samples/Code%20Examples/03%20Compile%20And%20Load%20Main/Ex02_MainTypeSelector.md)

### 04 - Referencing
_The following examples cover assembly referencing which allows compiled code to reference any assembly that is part of the game, external and also other compiled assemblies._
* [Reference Assembly](https://github.com/TrivialInteractive/Roslyn-CSharp-2.0-Samples/blob/main/Samples/Code%20Examples/04%20Referencing/Ex01_ReferenceAssembly.md)
* [Reference Compiled Code](https://github.com/TrivialInteractive/Roslyn-CSharp-2.0-Samples/blob/main/Samples/Code%20Examples/04%20Referencing/Ex02_ReferenceCompiledCode.md)


_More samples to come soon..._