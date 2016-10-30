![SOLID](http://www.csharpstar.com/wp-content/uploads/2016/01/SOLID.jpg)

So, as you can see above SOLID is acronym where every single letter represents a single OO principle. And in this article we will try to figure out where in our project with pattern every single principle.

# S - Single responsibility

_"There should not be more than one reason for a class to change, or a class should always handle single functionality. If you put more than one functionality in one class it introduce coupling between two functionality and even if you change one functionality there is chance you broke coupled functionality,  which require another round of testing to avoid any surprise on production environment."_

In our project we have many examples of supporting this principle. For example, in chapter for "Iterator pattern" we have 2 classes for storing collections and for iterating through the collection. One of these class is **CentralDistrictCatalog** and the other is **CentralDistrictIterator**. 

**CentralDistrictCatalog** is responsible for storing, adding and removing items into/from collection. **CentralDistrictIterator** is responsible only for iterating. 

So, each of these classes have only one responsibility and they have low coupling. If we will change iteration method in **CentralDistrictIterator** class (for example, getting only odd items) it will not affect **CentralDistrictCatalog**.