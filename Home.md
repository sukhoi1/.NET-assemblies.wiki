Terminology:

> See also (IIS, AppPool, Process, App, Heap, Thread, Code, Assemblies) dependency:
> https://github.com/sukhoi1/Architecture/wiki/2.-IIS,-AppPool,-Process,-App,-Heap,-Thread,-Code,-Assemblies

0. managed/unmanaged code, OS, where is stored machine code;
1. .NET: 

   * CLR: IL + JIT compiler, 
   * .NET Framework class library (and GAC), 
   * CLR: Garbage collector;

2. ILDASM/ILASM, CMD: assembly, manifest;
3. Strong named assembly, GAC; Public and private key; SN.exe/GACUTIL.exe; satellite assembly, dll hell;

   * Name
   * Public key
   * Language
   * Version (backward compatibility, major version, SOLID: open-closed principle)

4. Binding redirect:
https://www.youtube.com/watch?v=HjyBzx23h98