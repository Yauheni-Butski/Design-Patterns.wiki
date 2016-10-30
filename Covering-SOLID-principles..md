![SOLID](http://www.csharpstar.com/wp-content/uploads/2016/01/SOLID.jpg)

So, as you can see above SOLID is acronym where every single letter represents a single OO principle. And in this article we will try to figure out where in our project with pattern every single principle.

# S - Single responsibility

_"There should not be more than one reason for a class to change, or a class should always handle single functionality. If you put more than one functionality in one class it introduce coupling between two functionality and even if you change one functionality there is chance you broke coupled functionality,  which require another round of testing to avoid any surprise on production environment."_

In our project we have many examples of supporting this principle. For example, in chapter for [Iterator pattern](https://github.com/Yauheni-Butski/Design-Patterns/wiki/11.-Iterator) we have 2 classes for storing collections and for iterating through the collection. One of these class is **CentralDistrictCatalog** and the other is **CentralDistrictIterator**. 

**CentralDistrictCatalog** is responsible for storing, adding and removing items into/from collection. **CentralDistrictIterator** is responsible only for iterating. 

So, each of these classes have only one responsibility and they have low coupling. If we will change iteration method in **CentralDistrictIterator** class (for example, for getting only odd items) it will not affect **CentralDistrictCatalog**.

# O - Open Closed Design Principle

_"Classes, methods or functions should be Open for extension (new functionality) and Closed for modification. This principle prevents someone from changing already tried and tested code. Ideally if you are adding new functionality only than your code should be tested and that's the goal of Open Closed Design principle."_

We again have many examples of this principle in our project, but lets focused on [Strategy](https://github.com/Yauheni-Butski/Design-Patterns/wiki/2.-Strategy) and [State](https://github.com/Yauheni-Butski/Design-Patterns/wiki/13.-State) patterns. (TODO. В Состоянии нам да, может потребоваться при добавлении нового состояния изменить другое состояние которое будет осуществлять смену, но всё равно, это не будет влиять на остальные состояния, так что всё это хорошо инкапсулировано)