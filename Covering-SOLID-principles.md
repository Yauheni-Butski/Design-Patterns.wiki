![SOLID](http://www.csharpstar.com/wp-content/uploads/2016/01/SOLID.jpg)

So, as you can see above SOLID is acronym where every single letter represents a single OO principle. And in this article we will try to figure out where in our project with pattern every single principle.

# S - Single responsibility

_"There should not be more than one reason for a class to change, or a class should always handle single functionality. If you put more than one functionality in one class it introduce coupling between two functionality and even if you change one functionality there is chance you broke coupled functionality,  which require another round of testing to avoid any surprise on production environment."_

In our project we have many examples of supporting this principle. For example, in chapter for [Iterator pattern](https://github.com/Yauheni-Butski/Design-Patterns/wiki/11.-Iterator) we have 2 classes for storing collections and for iterating through the collection. One of these class is **CentralDistrictCatalog** and the other is **CentralDistrictIterator**. 

**CentralDistrictCatalog** is responsible for storing, adding and removing items into/from collection. **CentralDistrictIterator** is responsible only for iterating. 

So, each of these classes have only one responsibility and they have low coupling. If we will change iteration method in **CentralDistrictIterator** class (for example, for getting only odd items) it will not affect **CentralDistrictCatalog**.

# O - Open Closed Design Principle

_"Classes, methods or functions should be Open for extension (new functionality) and Closed for modification. This principle prevents someone from changing already tried and tested code. Ideally if you are adding new functionality only than your code should be tested and that's the goal of Open Closed Design principle."_

We again have many examples of this principle in our project, but lets focus on [Strategy](https://github.com/Yauheni-Butski/Design-Patterns/wiki/2.-Strategy) and [State](https://github.com/Yauheni-Butski/Design-Patterns/wiki/13.-State) patterns. 

For example in our Strategy pattern example we have base class **Pokemon.cs**. This class have method for checking pokemon's combat suitability. And we have several classes with different rules for checking combat suitability. **Our design allow us to add any new class with new rule without changing existing rules or Pokemon.cs class.** So we can say that our code closed for modifications (because adding any new rules will be without any changes in existing code) and open for modification (because we have ability to add any new rule easy).

State pattern very similar to Strategy pattern, but can have one **BUT**... In our example we have class **Weapon.cs** and several classes that represent States for this class. We can easy add any new State for our Weapon and determine how Weapon will work when it be in this state. But in case with State pattern **we probably should be forced to change some existing States**, for implementation changing states from one to another.

So, State pattern not so exactly covers Open/Closed principle, but our code still have good design and encapsulation.

# L - Liskov Substitution Principle (LSP)

_"Derived class or sub class must enhance functionality, but not reduce them._

_Subtypes must be substitutable for super type i.e. methods or functions which uses super class type must be able to work with object of sub class without any issue"_

Lets overview this principle based on our examples from [Factory Method](https://github.com/Yauheni-Butski/Design-Patterns/wiki/4.-Factory-Method) patter and [Composite pattern](https://github.com/Yauheni-Butski/Design-Patterns/wiki/12.-Composite).

In our **Factory Method** pattern example we have **ViewManager** that can create needed Viewer based on file type that should be opened. This is good example, because we have many classes for implementation different viewers, but our client code can easy work with all of them, because it can work with base **ViewManager.cs** class. So it is mean that all **ViewManager.cs**'s **descendants don't reduce base class, they enhance him**.

And the other point that our code covers LSP is that in client code for method **Open(), we don't have if-else statements** for determining what is type of Viewer. We just simple call **.Open()** method without any worries about concrete type of Viewer. So we use IS-SUBSTITUTABLE-FOR relations instead of IS-A.

Another our example is **Composite pattern**. And in that case some of you can say that this example doesn't covers LSP. And maybe you are right...

In this example we have created common interface **IMapComponent** for both types of our hierarchy - for nodes and for leaves. Lets remember this interface:
```cs
    public interface IMapComponent
    {
        string Name { get; }
        int Code { get; }
        string Type { get; }
        int Number { get; }
        void Show();
        IMapComponent FindChildByName(string name);
        void AddComponent(IMapComponent component);
    }
```
For Composite pattern - nodes and leaves should look like the same object for client code. It is a goal of Composite pattern. It means that even leaves (in our example it is **Building**) should implement methods **FindChildByName** and **AddComponent**. For these leaves (Buildings) these methods will throw **new System.NotImplementedException()**.

This example shows that LSP principle not supported here, but we choose this way consciously. This is a design decision; we could take the design in the other direction and separate out the responsibilities into interfaces. This would make our design safe, in the sense that any inappropriate calls on elements would be caught at compile time or runtime, but we'd lose transparency and our code would have to use conditionals and the **is instance of ** statements.

# I - Interface Segregation principle (ISP)

_"Interface Segregation Principle stats that, a client should not implement an interface, if it doesn't use that. This happens mostly when one interface contains more than one functionality, and client only need one functionality and not other."_

Interface design is tricky job because once you release your interface you can not change it without breaking all implementation. Another benefit of this design principle is, interface has disadvantage to implement all method before any class can use it so having single functionality means less method to implement.

In our project we have many good examples that cover this principle, because we strive to create small interfaces with single responsibility. For example our [Command pattern implementation](https://github.com/Yauheni-Butski/Design-Patterns/wiki/7.-Command) have interface with only 2 methods : **Execute()** and **Undo()**. 

And in [Iterator pattern](https://github.com/Yauheni-Butski/Design-Patterns/wiki/11.-Iterator) we also have small interface with 2 methods : **HasNext()** and **Next()**. 

Some bad example is also [Composite pattern](https://github.com/Yauheni-Butski/Design-Patterns/wiki/12.-Composite) where some leaves (in our example it is Building class) should implement interface that they don't use.

# D - Dependency Inversion principle

_"Is a technique for achieving loose coupling between objects and their collaborators, or dependencies. Rather than directly instantiating collaborators, or using static references, the objects a class needs in order to perform its actions are provided to the class in some fashion."_

_"High level modules should not depend on low level modules; both should depend on abstractions. Instead of referencing specific implementations, classes, request abstractions (typically interfaces) which are provided to them when they are constructed"_

The good example of this principle is our [Template Method pattern](https://github.com/Yauheni-Butski/Design-Patterns/wiki/10.-Template-method). In this example we have algorithm for creating weapon. Creating weapon consists from several steps. And some of these steps should be provided by descendants, because can have different types of weapons that should implement some steps very specifically.

In our example we have base abstract class **WeaponBase**. And descendant - **HeavyAlienGun**. So, WeaponBase class is our hight-level component. It has control over the algorithm for the recipes, and calls on the subclasses only when they're needed for an implementation of a method.

Our client code depends on the **WeaponBase** abstraction rather than a concrete, which reduces dependencies in the overall system.

**HeavyAlienGun** is our low-level class. He never calls the abstract class directly without being "called" first.