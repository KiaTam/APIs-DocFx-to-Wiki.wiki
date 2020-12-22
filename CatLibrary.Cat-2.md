   Class Cat<T, K> | docfx seed website           

Toggle navigation [![](../logo.svg)](../index.html) 

[Show / Hide Table of Contents](#sidetoggle)

Class Cat<T, K>
===============

Here's main class of this _Demo_.

You can see mostly type of article within this class and you for more detail, please see the remarks.

this class is a template class. It has two Generic parameter. they are: `T` and `K`.

The extension method of this class can refer to [ICatExtension](CatLibrary.ICatExtension.html) class

##### Inheritance

[Object](https://docs.microsoft.com/dotnet/api/system.object)

Cat<T, K>

##### Implements

[ICat](CatLibrary.ICat.html)

[IAnimal](CatLibrary.IAnimal.html)

###### **Namespace**: [CatLibrary](CatLibrary.html)

###### **Assembly**: CatLibrary.dll

##### Syntax

    public class Cat<T, K> : object, ICat, IAnimal where T : class, new()
        where K : struct

##### Type Parameters

| Name | Description |
| --- | --- |
| T | 
This type should be class and can new instance.

 |
| K | 

This type is a struct type, class type can't be used for this parameter.

 |

##### **Remarks**

Here's all the content you can see in this class.

##### **Examples**

Here's example of how to create an instance of this class. As T is limited with `class` and K is limited with `struct`.

        var a = new Cat(object, int)();
        int catNumber = new int();
        unsafe
        {
            a.GetFeetLength(catNumber);
        }

As you see, here we bring in **pointer** so we need to add `unsafe` keyword.

### Constructors

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_Cat_2__ctor.md&value=---%0Auid%3A%20CatLibrary.Cat%602.%23ctor%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L122)

#### Cat()

Default constructor.

##### Declaration

    public Cat()

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_Cat_2__ctor__0_.md&value=---%0Auid%3A%20CatLibrary.Cat%602.%23ctor(%600)%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L128)

#### Cat(T)

Constructor with one generic parameter.

##### Declaration

    public Cat(T ownType)

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| T | ownType | 
This parameter type defined by class.

 |

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_Cat_2__ctor_System_String_System_Int32__System_String_System_Boolean_.md&value=---%0Auid%3A%20CatLibrary.Cat%602.%23ctor(System.String%2CSystem.Int32%40%2CSystem.String%2CSystem.Boolean)%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L137)

#### Cat(String, out Int32, String, Boolean)

It's a complex constructor. The parameter will have some attributes.

##### Declaration

    public Cat(string nickName, out int age, string realName, bool isHealthy)

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| [String](https://docs.microsoft.com/dotnet/api/system.string) | nickName | 
it's string type.

 |
| [Int32](https://docs.microsoft.com/dotnet/api/system.int32) | age | 

It's an out and ref parameter.

 |
| [String](https://docs.microsoft.com/dotnet/api/system.string) | realName | 

It's an out paramter.

 |
| [Boolean](https://docs.microsoft.com/dotnet/api/system.boolean) | isHealthy | 

It's an in parameter.

 |

### Fields

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_Cat_2_isHealthy.md&value=---%0Auid%3A%20CatLibrary.Cat%602.isHealthy%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L231)

#### isHealthy

Field with attribute.

##### Declaration

    public bool isHealthy

##### Field Value

| Type | Description |
| --- | --- |
| [Boolean](https://docs.microsoft.com/dotnet/api/system.boolean) |  |

### Properties

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_Cat_2_Age.md&value=---%0Auid%3A%20CatLibrary.Cat%602.Age%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L213)

#### Age

Hint cat's age.

##### Declaration

    protected int Age { get; set; }

##### Property Value

| Type | Description |
| --- | --- |
| [Int32](https://docs.microsoft.com/dotnet/api/system.int32) |  |

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_Cat_2_Item_System_String_.md&value=---%0Auid%3A%20CatLibrary.Cat%602.Item(System.String)%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L204)

#### Item\[String\]

This is index property of Cat. You can see that the visibility is different between `get` and `set` method.

##### Declaration

    public int this[string a] { protected get; set; }

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| [String](https://docs.microsoft.com/dotnet/api/system.string) | a | 
Cat's name.

 |

##### Property Value

| Type | Description |
| --- | --- |
| [Int32](https://docs.microsoft.com/dotnet/api/system.int32) | 
Cat's number.

 |

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_Cat_2_Name.md&value=---%0Auid%3A%20CatLibrary.Cat%602.Name%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L255)

#### Name

EII property.

##### Declaration

    public string Name { get; }

##### Property Value

| Type | Description |
| --- | --- |
| [String](https://docs.microsoft.com/dotnet/api/system.string) |  |

### Methods

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_Cat_2_CalculateFood_DateTime_.md&value=---%0Auid%3A%20CatLibrary.Cat%602.CalculateFood(DateTime)%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L145)

#### CalculateFood(DateTime)

It's a method with complex return type.

##### Declaration

    public Dictionary<string, List<int>> CalculateFood(DateTime date)

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| DateTime | date | 
Date time to now.

 |

##### Returns

| Type | Description |
| --- | --- |
| Dictionary<[String](https://docs.microsoft.com/dotnet/api/system.string), List<[Int32](https://docs.microsoft.com/dotnet/api/system.int32)\>> | 
It's a relationship map of different kind food.

 |

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_Cat_2_Equals_System_Object_.md&value=---%0Auid%3A%20CatLibrary.Cat%602.Equals(System.Object)%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L165)

#### Equals(Object)

Override the method of `Object.Equals(object obj).`

##### Declaration

    public override bool Equals(object obj)

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| [Object](https://docs.microsoft.com/dotnet/api/system.object) | obj | 
Can pass any class type.

 |

##### Returns

| Type | Description |
| --- | --- |
| [Boolean](https://docs.microsoft.com/dotnet/api/system.boolean) | 
The return value tell you whehter the compare operation is successful.

 |

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_Cat_2_GetTailLength_System_Int32__System_Object___.md&value=---%0Auid%3A%20CatLibrary.Cat%602.GetTailLength(System.Int32*%2CSystem.Object%5B%5D)%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L174)

#### GetTailLength(Int32\*, Object\[\])

It's an `unsafe` method. As you see, `catName` is a **pointer**, so we need to add `unsafe` keyword.

##### Declaration

    public long GetTailLength(int *catName, params object[] parameters)

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| [Int32](https://docs.microsoft.com/dotnet/api/system.int32)\* | catName | 
Thie represent for cat name length.

 |
| [Object](https://docs.microsoft.com/dotnet/api/system.object)\[\] | parameters | 

Optional parameters.

 |

##### Returns

| Type | Description |
| --- | --- |
| [Int64](https://docs.microsoft.com/dotnet/api/system.int64) | 
Return cat tail's length.

 |

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_Cat_2_Jump__0__1_System_Boolean__.md&value=---%0Auid%3A%20CatLibrary.Cat%602.Jump(%600%2C%601%2CSystem.Boolean%40)%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L154)

#### Jump(T, K, ref Boolean)

This method have attribute above it.

##### Declaration

    public void Jump(T ownType, K anotherOwnType, ref bool cheat)

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| T | ownType | 
Type come from class define.

 |
| K | anotherOwnType | 

Type come from class define.

 |
| [Boolean](https://docs.microsoft.com/dotnet/api/system.boolean) | cheat | 

Hint whether this cat has cheat mode.

 |

### Events

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_Cat_2_ownEat.md&value=---%0Auid%3A%20CatLibrary.Cat%602.ownEat%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L223)

#### ownEat

Eat event of this cat

##### Declaration

    public event EventHandler ownEat

##### Event Type

| Type | Description |
| --- | --- |
| EventHandler |  |

### Operators

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_Cat_2_op_Addition_CatLibrary_Cat__0__1__System_Int32_.md&value=---%0Auid%3A%20CatLibrary.Cat%602.op_Addition(CatLibrary.Cat%7B%600%2C%601%7D%2CSystem.Int32)%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L183)

#### Addition(Cat<T, K>, Int32)

Addition operator of this class.

##### Declaration

    public static int operator +(Cat<T, K> lsr, int rsr)

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| [Cat](CatLibrary.Cat-2.html)<T, K> | lsr | 
...

 |
| [Int32](https://docs.microsoft.com/dotnet/api/system.int32) | rsr | 

 |

##### Returns

| Type | Description |
| --- | --- |
| [Int32](https://docs.microsoft.com/dotnet/api/system.int32) | 
Result with _int_ type.

 |

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_Cat_2_op_Explicit_CatLibrary_Cat__0__1___CatLibrary_Tom.md&value=---%0Auid%3A%20CatLibrary.Cat%602.op_Explicit(CatLibrary.Cat%7B%600%2C%601%7D)~CatLibrary.Tom%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L196)

#### Explicit(Cat<T, K> to Tom)

Expilicit operator of this class.

It means this cat can evolve to change to Tom. Tom and Jerry.

##### Declaration

    public static explicit operator Tom(Cat<T, K> src)

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| [Cat](CatLibrary.Cat-2.html)<T, K> | src | 
Instance of this class.

 |

##### Returns

| Type | Description |
| --- | --- |
| [Tom](CatLibrary.Tom.html) | 
Advanced class type of cat.

 |

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_Cat_2_op_Subtraction_CatLibrary_Cat__0__1__System_Int32_.md&value=---%0Auid%3A%20CatLibrary.Cat%602.op_Subtraction(CatLibrary.Cat%7B%600%2C%601%7D%2CSystem.Int32)%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L188)

#### Subtraction(Cat<T, K>, Int32)

Similar with operaotr +, refer to that topic.

##### Declaration

    public static int operator -(Cat<T, K> lsr, int rsr)

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| [Cat](CatLibrary.Cat-2.html)<T, K> | lsr |  |
| [Int32](https://docs.microsoft.com/dotnet/api/system.int32) | rsr |  |

##### Returns

| Type | Description |
| --- | --- |
| [Int32](https://docs.microsoft.com/dotnet/api/system.int32) |  |

### Explicit Interface Implementations

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_Cat_2_CatLibrary_IAnimal_Eat.md&value=---%0Auid%3A%20CatLibrary.Cat%602.CatLibrary%23IAnimal%23Eat%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L237)

#### IAnimal.Eat()

EII method.

##### Declaration

    void IAnimal.Eat()

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_Cat_2_CatLibrary_IAnimal_Eat_System_String_.md&value=---%0Auid%3A%20CatLibrary.Cat%602.CatLibrary%23IAnimal%23Eat(System.String)%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L249)

#### IAnimal.Eat(String)

Implementation of Eat(food)

##### Declaration

    void IAnimal.Eat(string food)

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| [String](https://docs.microsoft.com/dotnet/api/system.string) | food | 
Food to eat

 |

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_Cat_2_CatLibrary_IAnimal_Eat__1___0_.md&value=---%0Auid%3A%20CatLibrary.Cat%602.CatLibrary%23IAnimal%23Eat%60%601(%60%600)%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L243)

#### IAnimal.Eat<Tool>(Tool)

EII template method.

##### Declaration

    void IAnimal.Eat<Tool>(Tool a)
        where Tool : class

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| Tool | a | 
Tool name.

 |

##### Type Parameters

| Name | Description |
| --- | --- |
| Tool | 
Tool for eat.

 |

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_Cat_2_CatLibrary_IAnimal_Item_System_Int32_.md&value=---%0Auid%3A%20CatLibrary.Cat%602.CatLibrary%23IAnimal%23Item(System.Int32)%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L262)

#### IAnimal.Item\[Int32\]

EII index.

##### Declaration

    string IAnimal.this[int a] { get; }

##### Parameters

| Type | Name | Description |
| --- | --- | --- |
| [Int32](https://docs.microsoft.com/dotnet/api/system.int32) | a | 
Cat's number.

 |

##### Returns

| Type | Description |
| --- | --- |
| [String](https://docs.microsoft.com/dotnet/api/system.string) | 
Cat's name.

 |

| [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_Cat_2_CatLibrary_ICat_eat.md&value=---%0Auid%3A%20CatLibrary.Cat%602.CatLibrary%23ICat%23eat%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A) [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L268)

#### ICat.eat

EII event.

##### Declaration

    event EventHandler ICat.eat

##### Returns

| Type | Description |
| --- | --- |
| EventHandler |  |

### Implements

[ICat](CatLibrary.ICat.html)

[IAnimal](CatLibrary.IAnimal.html)

*   [Improve this Doc](https://github.com/KiaTam/APIs-DocFx-to-Wiki/new/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/apiSpec/new?filename=CatLibrary_Cat_2.md&value=---%0Auid%3A%20CatLibrary.Cat%602%0Asummary%3A%20'*You%20can%20override%20summary%20for%20the%20API%20here%20using%20*MARKDOWN*%20syntax'%0A---%0A%0A*Please%20type%20below%20more%20information%20about%20this%20API%3A*%0A%0A)
*   [View Source](https://github.com/KiaTam/APIs-DocFx-to-Wiki/blob/bb1da5cce11150ed043dc9207b5a0da1fe7120c9/src/SampleClass1/CatLibrary/Class1.cs/#L113)

[Back to top](#top) Generated by **DocFX**