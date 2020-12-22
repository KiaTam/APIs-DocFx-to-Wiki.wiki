   Interface IAnimal | docfx seed website           

Toggle navigation [![](../logo.svg)](../index.html) 

[Show / Hide Table of Contents](#sidetoggle)

Interface IAnimal
=================

This is **basic** interface of all animal.

###### **Namespace**: [CatLibrary](CatLibrary.html)

###### **Assembly**: CatLibrary.dll

##### Syntax

    public interface IAnimal

### Properties

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_IAnimal_Item_System_Int32_.md&value=---%0Auid%3A%20CatLibrary.IAnimal.Item(System.Int32)%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L29)

#### Item\[Int32\]

Return specific number animal's name.

##### Declaration

    string this[int index] { get; }

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| [Int32](https://docs.microsoft.com/dotnet/api/system.int32) | index | 
Animal number.

 |

##### Property Value

| Type | Description |
| --- | --- |
| [String](https://docs.microsoft.com/dotnet/api/system.string) | 
Animal name.

 |

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_IAnimal_Name.md&value=---%0Auid%3A%20CatLibrary.IAnimal.Name%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L22)

#### Name

Name of Animal.

##### Declaration

    string Name { get; }

##### Property Value

| Type | Description |
| --- | --- |
| [String](https://docs.microsoft.com/dotnet/api/system.string) |  |

### Methods

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_IAnimal_Eat.md&value=---%0Auid%3A%20CatLibrary.IAnimal.Eat%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L34)

#### Eat()

Animal's eat method.

##### Declaration

    void Eat()

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_IAnimal_Eat_System_String_.md&value=---%0Auid%3A%20CatLibrary.IAnimal.Eat(System.String)%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L48)

#### Eat(String)

Feed the animal with some food

##### Declaration

    void Eat(string food)

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| [String](https://docs.microsoft.com/dotnet/api/system.string) | food | 
Food to eat

 |

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_IAnimal_Eat__1___0_.md&value=---%0Auid%3A%20CatLibrary.IAnimal.Eat%60%601(%60%600)%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L41)

#### Eat<Tool>(Tool)

Overload method of eat. This define the animal eat by which tool.

##### Declaration

    void Eat<Tool>(Tool tool)
        where Tool : class

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| Tool | tool | 
Tool name.

 |

##### Type Parameters

| Name | Description |
| --- | --- |
| Tool | 
It's a class type.

 |

*   [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_IAnimal.md&value=---%0Auid%3A%20CatLibrary.IAnimal%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A)
*   [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L16)

[Back to top](#top) Generated by **DocFX**