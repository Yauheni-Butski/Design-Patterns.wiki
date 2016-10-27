# Design Pattern
C# .NET solution with examples of design patterns. Based on book "Head first Design Patterns"

[1. Observer](https://github.com/Yauheni-Butski/Design-Patterns/wiki/Main#1-observer)

* 1.1. Custom Observer

* 1.2. Event observer

[2. Strategy](https://github.com/Yauheni-Butski/Design-Patterns/wiki/Main#2-strategy)

[3. Decorator](https://github.com/Yauheni-Butski/Design-Patterns/wiki/Main#3-decorator)

[4. Factory Method](https://github.com/Yauheni-Butski/Design-Patterns/wiki/Main#4-factory-method)

[5. Abstract Factory](https://github.com/Yauheni-Butski/Design-Patterns/wiki/Main/Main#5-abstract-factory)

[6. Singleton](https://github.com/Yauheni-Butski/Design-Patterns/wiki/Main#6-singleton)

[7. Command](https://github.com/Yauheni-Butski/Design-Patterns/wiki/Main#7-command)

[8. Adapter](https://github.com/Yauheni-Butski/Design-Patterns/wiki/Main#8-adapter)

[9. Facade](https://github.com/Yauheni-Butski/Design-Patterns/wiki/Main#9-facade)

[10. Template Method](https://github.com/Yauheni-Butski/Design-Patterns/wiki/Main#10-template-method)

[11. Iterator](https://github.com/Yauheni-Butski/Design-Patterns/wiki/Main#11-iterator)

[12. Composite](https://github.com/Yauheni-Butski/Design-Patterns/wiki/Main#12-composite)

[13. State](https://github.com/Yauheni-Butski/Design-Patterns/wiki/Main#13-state)

---------------------------------------------
# 1. Observer

![Observer](http://static.tvtropes.org/pmwiki/pub/images/Binoculars153131copy8small_5303.jpg)

Implement example of source of news (NewsSubject). NewsSubject can publish news. Every news can have a users' comments.
And some of widgets (INewsWidgetObserver members) would like to be notified in the moment when new news has been published. Every news widget shows received news differently.

In current example we have follow observers:

1) **FullNewsWidget** - shows all of news attributes: header, main photo, text, date of creation.

2) **ShortCommentedNewsWidget** - shows only header of news and list of users' comments.

3) **ShortNewsWidget** - shows only header of news.

Also, current example illustrates *"Pull"* and *"Push"* NewsSubject working modes. All of the widgets received latest news, so all of them working in *Pull* mode.

**ShortCommentedNewsWidget** is working in *"Pull"* and *"Push"* modes. As all the other widgets he receives latest news, but after that he makes request for comments for this news.

**1.1 Custom Observer**

In Custom Observer example implementation was made without using delegates and events.

**1.2 Event Observer**

In Event Observer example implementation was made with delegate and events functionality in .NET.

# 2. Strategy

In this example we have different types of pokemons. Base abstract class *Pokemon.cs* have common parameters for all other pokemon types. Each type of pokemons, like *WaterPokemon.cs*, *FirePokemon.cs*, *ElectricPokemon.cs*, have different behaviour for *Attack()* and *Evolution()*.

But in Pokemon World we have many types of battles. And, for example in some case is better to choose big *WaterPokemon.cs*, but in some case small. For some battles it is better to choose only young and male pokemon. 

So, for any kind of pokemns we can have different rules for accept decision "Is this pokemon good for current battle or not?"

Pattern Strategy help to us change validation rules for any type of pokemons.

# 3. Decorator

In this example we have HTML elements which can be rendered into HTML mockup string. So, we have base class **HtmlElement.cs**. This class have 2 fields: **Name** and **IsPair** for storing information about name of element and information about is it element pair or not. And also this class has one abstract method **GetRenderString()**. This method should convert HTML elemnt object into html mockup string. Every HTML element can be rendered with own logic, so this method is abstract, so every descendants should emplement their own logic of this method.

Also, **HtmlElements.cs** doesn't know anything about styles. So, we have different decorators, descendants of **StyleDecorator.cs** for adding styles to html elements. With this possibility we can create html element and  decorate him with one or more style decorators. 

During getting render string of html element, each decorator will add by chain his style into render string. So, in our system we still work with **HtmlElement.cs** object but now we have styles in render string.

P.S. Each decorator can have his own logic for adding style into render string, but now in my example all decorators have similar logic, so I moved this functionality into base class **StyleDecorator.cs**

# 4. Factory Method

In this example we would like to open many types of files in needed viewer/program. For example we have files: *‘file.doc’, ‘player.docx’, ‘table.xls’, ‘changes.patch’, ‘notes.txt’, ‘styles.css’* and etc. Some files should be open in needed viewer (for example *‘player.doc’* can be opened in Word 2003), some files we can open in different viewer (for example *’styles.css’* we can open in Notepad++ or in Visual Studio). 

Clients work through class **ViewManager.cs**, so they know that **ViewManager.cs** can open necessary file through method **Open(string fileName)** and that they just need to send filename as parameter.

**ViewManager.cs** is *abstract class*. He have 2 methods:

* void Open(string fileName)

* abstract IViewer GetViewer(string fileName)

**GetViewer** is our **Factory Method**. **ViewManager.cs** doesn't know what type of file should be opened in what viewers. And he delegate this responsibilities to his successors. So, **ViewManager.cs** doesn’t know how exactly will be created needed viewer and what viewer will be created. He just know that **GetViewer** will return something that implement *interface* **IViewer** and that it can be *Open()*.

**ViewManager.cs** calls **GetViewer(string fileName)** from **Open(string fileName)** method.

Successors of **ViewManager.cs** can resolve what type of file should be opened in what viewers. In current example we have 3 successors (**Concreate ViewManagers**):

* MSOfficeViewManager.cs

* NotepadPlusPlusViewManager.cs

* VisualStudioViewManager.cs

For example, **MSOfficeViewManager.cs** know about all file extensions that supported by MS Office products. And he can resolve that file *‘file.doc’* should be opened in program MS Word 2007, file *‘player.docx’* should be opened in program MS Word 2010 and file *‘table.xls’* should be opened in MS Excel. 

Also, we can open, for example *’style.css’*, in Visual Studio and in Notepad++ by changing concreate view manager in runtime.

So, the main benefit and description for this pattern is that **subclasses decide which concrete classes will be created**.

# 5. Abstract Factory

Ok, enough these examples for kids! Now we would like to create amazing game **"Super Smash Big-Boom Crash!!!"**. In our game will be teams of people that will fight against each other with different guns. Big-Boom amazing guns!
Now is ready pre-alpha version. And we have **only one type of guns**, it is "BFG" - Big Fucking Gun. BFG - it is the coolest type of guns in the game. It is super-gun. _(In future we will add few type of guns, for example "Melee Weapon", "Long rage weapon", "Heavy weapon" and etc... Or maybe will not add...)_

Our main feature is that **for each team will be uniq weapon**. For example, for **Red Team** will be available BFG that shoots with bananas, have big ship cannon barrel, have laser scope and chainsaw as under barrel. For **Yellow Team** will be available BFG that shoots with plasma, have short thin metal barrel, have optical scope and flamethrower as under barrel.

**Implementation:**

Now we have only 2 teams, but in future we can add more teams. And for each team we should be available create uniq weapon. So, each team should work with own **weapon factory**,which will know how BFG should be created.
In our example we have base class **Weapon.cs** that implements **IWeapon.cs** interface.
**IWeapon.cs** determines 2 methods:
* Prepare() - get necessary weapon's accessories for creating weapon.
* Print() - print information about weapon.

Base **abstract class Weapon.cs** consists of follow weapon's parts:
* Ammo
* Barrel
* Bayonet
* Butt
* Scope
* Silencer
* Stock
* Under barrel

This class have **abstract factory method** - Prepare(), because each type of Weapon, each successor, should implement own implementation. _(For example, some weapon can be created without silencer and under barrel)_

Class **BigFuckingGunWeapon.cs** is successor of **Weapon.cs**. This class receive in constructor **IWeaponAccessoryFactory.cs**, because he should know, from which factory he should takes weapon accessories.
After that he used factory for taking accessories in method **Prepare()**.

Interface **IWeaponAccessoryFactory.cs** determines follow methods:
* ISilencer CreateSilencer();
* IScope CreateScope();
* IButt CreateButt();
* IBarrel CreateBarrel();
* IUnderBarrel CreateUnderBarrel();
* IStock CreateStock();
* IBayonet CreateBayonet();
* IAmmo CreateAmmo();

Each concrete IWeaponAccessoryFactory's successor implement these methods, because only concrete factory know about which exactly accessory should be used.

For example, now we have **TeamRedWeaponAccessoryFactory.cs** and **TeamYellowWeaponAccessoryFactory.cs**.

TeamRedWeaponAccessoryFactory uses for BFG  BananaAmmo(), LaserScope(), ChainsawUnderBarrel() and etc.

TeamYellowWeaponAccessoryFactory uses for BFG PlasmaAmmo(), OpticalScope(), FlamethrowerUnderBarrel() and etc.

For each WeaponAccessory we have interface **IWeaponAccessory.cs** which determines method **string GetName()**.

Each of accessory interfaces inherits from *IWeaponAccessory.cs*. (For example, _public interface IAmmo : IWeaponAccessory_).

**On client side:**

On client side for creating BFG for necessary team we should:

1) Create needed factory

`IWeaponAccessoryFactory teamRedFactory = new TeamRedWeaponAccessoryFactory();`

2) Create needed type of weapon and push to him factory

`Weapon teamRedWeapon = new BigFuckingGunWeapon("Team Red BFG Weapon", teamRedFactory);`

3) Call print for creating weapon and printing information about him.

`teamRedWeapon.Print();`

# 6. Singleton

![Singleton](http://content.screencast.com/users/Gambit_Minsk/folders/Jing/media/1356cb1e-c962-44e1-9e4f-f2f5e2411632/2016-09-19_1203.png)

Pattern "Singleton" not so difficult and not so big, but this pattern can have several variants of implementation. I have chosen one and will try to explain all features.

So, in this example we want to create simple instance for getting new unique identifier for any request. Our instance should store last identifier, increment and return it for any request and save changed value. So, it means that our instance should be always unique. We want to prevent creating any new object of our instance. We want that at any time in system have been only one object of our instance.

And who can help us with that? Yes, "Singleton" pattern can help us with it!
 
 I called my class for instance as "IdentifierMaker". This class is **sealed**, because we don't want inherit from him:
```cs
using System;
using System.Threading;

namespace Singleton
{
    internal sealed class IdentifierMaker
    {
        private static readonly Lazy<IdentifierMaker> Instance = new Lazy<IdentifierMaker>(
                                                                         () => new IdentifierMaker());

        private int _lastIdentifier;

        private IdentifierMaker()
        {
           _lastIdentifier = 0;
        }

        public static IdentifierMaker GetInstance()
        {
            return Instance.Value;
        }

        public int GetIdentifier()
        {
            return Interlocked.Increment(ref _lastIdentifier);
        }
    }
}
```


The most important parts in this code:

1. **private static** field for storing object of **IdentifierMaker** with Lazy<> wrapper.

    Lazy<> class from .NET 4 help us to create lazy initialization of **IdentifierMaker**. It means, that our unique object will be created only during the first request and not before.

    **How we can do it without using Lazy<>?** We can use nested class with a static constructor as instance storage. This make compiler don't add mark **BeforeFieldInit** and creation of instance will be during the first request.

2. Initialization during declaration.

    It help us don't write code for locking creating of instance, cause initialization of _static _field is thread safe.

    **How we can do thread safe creation of instance without initialization during declaration?** So, in our **GetInstance()** method we can use **'Double checked locking'** pattern which avoids locking each time the method is invoked. It can looks something like this:
    ```cs
        public static IdentifierMaker GetInstance()
        {
		  if (Instance == null)
          {
            lock (syncLock)
            {
              if (Instance == null)
              {
                Instance = new IdentifierMaker();
              }
            }
          }
		  
          return Instance;
        }
    ```
3. Thread safety during getting new identifier.

    So, our creation of instance without using _lock()_, because using lock is very expensive and if we can do thread safety without _lock()_ - it is good. But in our code we have one more place that should be thread safety. It is method **GetIdentifier()**. In this method we do 3 operation: incrementing **_lastIdentifier**, assignment to a variable for response, assignment updated value to **_lastIdentifier** variable.
    For making this method thread safety and don't use _lock()_ I use **Interlocked.Increment**:
    ```cs
        public int GetIdentifier()
        {
            return Interlocked.Increment(ref _lastIdentifier);
        }
    ```

    I use **Interlocked.Increment()** against **lock()** because the **Interlocked.Increment** will have better performance than lock(). Just take a look at the IL and Assembly where you will see that Increment turns into a "bus lock" statement and its variable is directly incremented (x86) or "added" to (x64). This "bus lock" statement locks the bus to prevent another CPU from accessing the bus while the calling CPU does its operation. Now, take a look at the C# lock() statement's IL. Here you will see calls to **Monitor **in order to begin or end a section.
    
    In other words, .Net lock() statement is doing a lot more than the .Net **Interlocked.Increment**.

That is all. For checking my code in multithreading system, I wrote class **Worker.cs**:
```cs
using System;
using System.Threading;

namespace Singleton
{
    public class Worker
    {
        private readonly string _workerName;

        public Worker(string workerName)
        {
            _workerName = workerName;
        }

        public void DoWork()
        {
            for (var i = 0; i < 10; i++)
            {
                IdentifierMaker instance = IdentifierMaker.GetInstance();
                Thread.Sleep(3000);
                var identifier = instance.GetIdentifier();
                var message = string.Format("{0} getting identifier #{1}", _workerName, identifier);
                Console.WriteLine(message);
            }
        }
    }
}
```
And from **Program.cs** I launch 4 threads that calls DoWork() method. This method gets instance and gets an identifier in cycle. Also, I make current thread sleep for 3 seconds in each iteration. 

So, as a result, we should see 40 numbers from 1 to 40.

# 7. Command

In this example I have implemented a real game. Really, you can pull this project and play! Astonishing...but real!

In this game you can play for Hero. Your hero can move on map, can shoot, can reload his weapon and can make super-hero-attack. Also, you can save your game in any moment and load it back. And of course you always can undo your previous action in game.

![Game controller](http://images3.tcdn.com.br/img/img_prod/374123/1495_2_20140627221327.jpg)

So, some keys for playing on keyboard:
* **UpArrow** - Move Up
* **LeftArrow**- Move Left
* **RightArrow**- Move Right
* **DownArrow** - Move Down
* **Space** - Shoot
* **S** - :boom: Super Attack
* **U** - Undo previous action
* **F5** - Save game
* **F8** - Load saved game

"Ok, Alfonso John Romero, but where is it Command pattern?" Let's see:

**Implementation:**

**1) Support Basic Command**

I have interface **ICommand** that looks like this:
```cs
namespace Command.Command.Base
{
    public interface ICommand
    {
        void Execute();
        void Undo();
    }
}
```
And several command-classes which implement this interface. For example MoveUpCommand and WeaponShotCommand:

```cs
using Command.Command.Base;
using Command.GameObjects.GamePerson.Base;

namespace Command.Command
{
    public class MoveUpCommand : ICommand
    {
        private readonly Person _person;

        public MoveUpCommand(Person person)
        {
            _person = person;
        }

        public void Execute()
        {
            _person.GoUp();
        }

        public void Undo()
        {
            _person.GoDown();
        }
    }
}
```
```cs
using Command.Command.Base;
using Command.GameObjects.GameWeapon.Base;

namespace Command.Command
{
    class WeaponShotCommand : ICommand
    {
        private readonly Weapon _weapon;

        public WeaponShotCommand(Weapon weapon)
        {
            _weapon = weapon;
        }

        public void Execute()
        {
            _weapon.Shot();
        }

        public void Undo()
        {
            _weapon.AddCartridge();
        }
    }
}
```
All commands are parametrized. Movement's commands work with base class **Person.cs** and weapon's commands work with base class **Weapon.cs**. So, commands can execute some methods of Person or Weapon.

**2) Support Macro Command**

Macro command is a class that can represent a list of command that can be executed as single command. This is how it implemented:
```cs
    public class MacroCommand : ICommand
    {
        private readonly List<ICommand> _commands;

        public MacroCommand(List<ICommand> commands)
        {
            _commands = commands;
        }

        public void Execute()
        {
            foreach (var command in _commands)
            {
                command.Execute();
            }
        }

        public void Undo()
        {
            foreach (var command in _commands)
            {
                command.Undo();
            }
        }
    }
```
For example in my game, 'Super Attack'('Cycle Attack' in game) was implemented as Macro Command, because it is a complex of command in needed order: " Move Up, Shot, Move Right, Shot, Move Down, Shot, Move Left,Shot". Hero goes around and does shot into every of 4 directions.

**3) Support Undo previous action**

Interface **ICommand.cs** determines method **Undo()**. So, every command should know how his action can be canceled.
In my game the main class 'XBoxController.cs' have a **stack** where I store order of all executed commands. So, in game we can cancel every already executed actions one by one. In code this functionality looks like this:
```cs
 public class XBoxController
 {
        ............

        private readonly Stack<ICommand> _prevCommands;

        ............
        private void DoAction(ICommand button)
        {
            button.Execute();
            _prevCommands.Push(button);
        }

        ............

        private void UndoAction()
        {
            if (_prevCommands.Count != 0)
            {
                Console.Write("Undo:");
                var prevCommand = _prevCommands.Pop();
                prevCommand.Undo();
            }
        }

        ...........
 }
```
So, when we do any action we store him into **stack**. When we push a button for undo previous action we get the last command from stack and call his **Undo()** method.

**4) Support registration and loading commands**

To be honest, it is not full implementation of registration and loading commands after crashing. BUT in context of this game this implementation can be considered as a it. So, we have **Save** and **Load** functionality. In any moments we can save our game progress. In my example I save a game in memory, but this method could be overwritten for saving progress into file or data base.

This is how I have implemented this functionality in game:
```cs
public class XBoxController
{
        ............

        private readonly List<ICommand> _saveSlot;

        ............

        private void SaveGame()
        {
            _saveSlot.Clear();
            var prevCommandsArray = _prevCommands.ToArray();

            for (var i = prevCommandsArray.Length - 1; i >= 0; i--)
            {
                _saveSlot.Add(prevCommandsArray[i]);
            }

            Console.WriteLine("Your game was successfully saved!");
        }

        ............

        private void LoadGame()
        {
            Console.Clear();

            if (_saveSlot.Count == 0)
            {
                Console.WriteLine("You don't have saved game");
                return;
            }

            _prevCommands.Clear();
            foreach (var command in _saveSlot)
            {
                _prevCommands.Push(command);
                command.Execute();
            }

            Console.WriteLine("Your game was successfully loaded!");
        }

        ................

}
```
We have a field for saving all previous commands and when we push save button, we add all these commands into this slot. When we push load button, we check our save slot and if his not empty we execute and restore all of these commands in our stack.

**Benefits of using Command pattern in this example:**
* Our XBoxController doesn't know about commands that were bound with buttons.
* We can bind any actions for any buttons and change a control mode.
* Our actions are encapsulated in commands. So in feature we can add more actions for game easily.

# 8. Adapter

In this example we have implemented Adapter pattern based on our previous example from point [2. Strategy](https://github.com/Yauheni-Butski/Design-Patterns/wiki/Main#2-strategy).

![Adapter](https://s-media-cache-ak0.pinimg.com/564x/eb/d7/2e/ebd72e120931cb64812548e9efe616f6.jpg)

So, in our example we have interface **IPokemon.cs** and 2 classes that implement him - **FirePokemon.cs** and **WaterPokemon.cs**. And in our application we work with these classes. Our pokemons can attack and can evolve into next type.

All was fine until now. Our managers decided to add in our application mutants. "They look like a pokemons, isn't it? They can hit, so it is similar as pokemons' attack. They can mutate, so it is similar as pokemons' evolution, isn't it? So, we think that it should be easy to use them in our application as pokemons... Isn't it?"

No, our application code can work only with IPokemon interface. IPokemon interface and IMutant interface are different. They have different methods.

But, we can use mutants in our application **without changes in our client's code**.
**Adapter pattern can help convert interface into target interface with which our client's code can work. He implements interface, which are designed our classes and communicates with external classes for execution queries.**

Let's look in code. Our **IPokemon.cs** interface:
```cs
    public interface IPokemon
    {
        void Attack();
        void Evolve();
    }
```
And our **IMutant.cs** interface:
```cs
    public interface IMutant
    {
        void Hit();
        void Mutate();
        void RegenerateHealth();
    }
```

And our **MutantAdapter.cs** class:
```cs
    public class MutantAdapter : IPokemon
    {
        private readonly IMutant _mutant;

        public MutantAdapter(IMutant mutant)
        {
            _mutant = mutant;
        }

        public void Attack()
        {
            _mutant.Hit();
        }

        public void Evolve()
        {
            _mutant.Mutate();
        }
    }
```

The main steps for Adapter pattern:

1) Adapter implements interface **IPokemon.cs**, because our client code knows and can work only with this interface.

2) Adapter encapsulates object or objects that should be adapted into target interface. We do it in constructor.

3) Adapter implements all members of IPokemon interface as retargeting calls to encapsulated object.

So, how it looks on client code:
```cs
     //Mutant test
     Console.WriteLine("Mutant test:");
     IMutant cheburashka = new Cheburashka("Cheburashka", 100);
     cheburashka.Hit();
     cheburashka.Mutate();

     //Adapt mutant into pokemon
     IPokemon pokeRashka = new MutantAdapter(cheburashka);
     Console.WriteLine("Test using mutant as pokemon:");
     pokeRashka.Attack();
     pokeRashka.Evolve();
```
We can create object that implements **IMutant** interface and after that, we can create adapter that will encapsulate this object and use it as **IPokemon** member.

**Benefits of using Adapter pattern:**
* Сlient is separated from the implementation of the external interface. And if the external interface be change, the adapter will encapsulate these changes. So, we don't need change client code every time when external interface changes. 
* Since adapter uses composition, he can work with any descendant of encapsulated object.
* Adapter connects client code with interface, instead of current implementation, so we can use few adapters.

# 9. Facade


![Facade](http://imgc-cn.artprintimages.com/images/P-473-488-90/61/6151/AVAG100Z/posters/saul-steinberg-large-impressive-facades-stand-in-front-of-smaller-homes-new-yorker-cartoon.jpg)

Purpose of Facade pattern is that **he simplify difficult and large interface for more comfortable work**. If we have large sub-system with a lot of parts, we can implement Facade class that will provide common, most comfortable interface. So, Facade pattern provides simply interface for using functions of large sub-system, leaving access to whole functionality of sub-system.

In our example we have system for provides lessons and additional stuffs for learning. So in our system all of these items is **LearningItem** model.

```cs
    public class LearningItem
    {
        public int Id { get; set; }
        public string Title { get; set; }
        public string Description { get; set; }
        public string LanguageCode { get; set; }
        public int VersionNumber { get; set; }

        .....................
    }
```

Each learning item in our system have keywords (for easy way to be found) and also each item covers some [USA standards](https://en.wikipedia.org/wiki/Standards-based_education_reform_in_the_United_States). Also, we have a sub-system that helps to transfer our learning content as [Common Cartridge](https://www.imsglobal.org/cc/index.html). In simply words, Common Cartridge is a XML file format that allows to provide all needed information about learning item.

For example, simple structure for common cartridge that we will use in this example looks something like this:
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest identifier="1">
  <metadata>
    <general>
      <identifier>1</identifier>
      <title>Magic Numbers</title>
      <description>Learn how to divide numbers with Pr. Zero</description>
      <language>EN</language>
      <versionNumber>1</versionNumber>
    </general>
  </metadata>
  <keywords>
    <keyword>dividing</keyword>
    <keyword>calculation</keyword>
    <keyword>arithmetic</keyword>
  </keywords>
  <standards>
    <standard>1. Students will demonstrate concepts of number sense by using one-to-one correspondence, counting in sequence by ones from 1 to 20, counting backward from 10, recognizing numerals 0-9, and comparing sets of objects up to 10 by using vocabulary terms including more than, less than, most, or least.</standard>
    <standard>2. Number and Operations: Students will recognize that a whole object can be divided into parts.</standard>
    <standard>3. Dividing a whole object into equal parts.</standard>
  </standards>
</manifest>
```
In our example we want to get general information about learning item by identifier, after that we need to get his keywords, standards. Then, we need to send this information to common cartridge generator that will process this data and return corresponding XML document. And after that, we should compress this document with data compressor and pack it into file with necessary extension.

So, we need to do several steps for exporting learning item into cartridge. In client code it is takes many lines:
```cs
    var learningItemService = new LearningItemService();
    var keywordService = new KeywordService();
    var standardService = new StandardService();
    var cartridgeGenerator = new CartridgeGenerator();
    var dataCompressor = new DataCompressor();

    var selectedLearningItemId = 1;
    var learningItem = learningItemService.GetLearningItemById(selectedLearningItemId);
    var keywords = keywordService.GetKeywordsByLearningItemId(selectedLearningItemId);
    var standards = standardService.GetStandardsByLearningItemId(selectedLearningItemId);

    var cartridgeDocument = cartridgeGenerator.GenerateCartridge(learningItem, keywords, standards);
            
    //And finally, create needed file
    dataCompressor.Archive(cartridgeDocument, "cartridge.ccd");
```
We should:
* Create all needed services for getting learning item, keywords and standards.
* Create necessary cartridge generator.
* Create necessary data compressor.
* Get general information of learning item.
* Get corresponding keywords.
* Get corresponding standards.
* Generate cartridge
* Compress cartridge with data compressor.

And all of these should do our client code.

With Facade pattern we can simplify these steps for client code and provide for him simply way for generating cartridge. For this we have created **CommonCartridgeFacade class**:
```cs
    public class CommonCartridgeFacade
    {
        private readonly LearningItemService _learningItemService;
        private readonly KeywordService _keywordService;
        private readonly StandardService _standardService;

        private readonly CartridgeGenerator _cartridgeGenerator;
        private readonly DataCompressor _dataCompressor;

        public CommonCartridgeFacade(LearningItemService learningItemService,
                                     KeywordService keywordService,
                                     StandardService standardService,
                                     CartridgeGenerator cartridgeGenerator,
                                     DataCompressor dataCompressor)
        {
            _learningItemService = learningItemService;
            _keywordService = keywordService;
            _standardService = standardService;
            _cartridgeGenerator = cartridgeGenerator;
            _dataCompressor = dataCompressor;
        }

        public void ExportLearningItemIntoCartridge(int learningItemId, string cartridgeFileName)
        {
            var learningItem = _learningItemService.GetLearningItemById(learningItemId);
            var keywords = _keywordService.GetKeywordsByLearningItemId(learningItemId);
            var standards = _standardService.GetStandardsByLearningItemId(learningItemId);

            var cartridgeDocument = _cartridgeGenerator.GenerateCartridge(learningItem, keywords, standards);

            _dataCompressor.Archive(cartridgeDocument, cartridgeFileName);
        }
    }
```
And how this class made client code easier:
```cs
var commonCartridgeFacade = new CommonCartridgeFacade(learningItemService,
                                                      keywordService,
                                                      standardService,
                                                      cartridgeGenerator,
                                                      dataCompressor);

commonCartridgeFacade.ExportLearningItemIntoCartridge(selectedLearningItemId,
                                                      "cartridgeFacade.ccd");
```
Our client just should pass to Facade class identifier of learning item and file name for cartridge. So, for client code it is a pretty easier for using. Also, our client code separated from implementation of services, generators and data compressor, so it is don't need to change client code if some of these parts will be changed.

**Benefits of using Facade pattern:**
* Facade provides simply interface for using functions of large sub-system, leaving access to whole functionality of sub-system.
* Facade allows to decouple client code from specific sub-system. If sub-system be changed, update client code will be not needed, because all changes will be in Facade class.
* If sub-system gets too complex, we can introduce additional facades to form layers of subsystems.

# 10. Template Method

In this example we have implemented Template Method based on our previous example from [Abstract Factory](https://github.com/Yauheni-Butski/Design-Patterns/wiki/Main/Main#5-abstract-factory). In this example we wanted to create weapons for team. Every weapon consist from determined parts: ammo, barrel, bayonet, butt, scope, silencer, stock, under barrel. But for every team these parts can be different. So, every team have their own weapon factory which knows how each weapon's part should be created. And when we create some type of weapon for needed team we create parts based on team's factory.

For example:
```cs
    public class BigFuckingGunWeapon : Base.Weapon
    {
        private readonly IWeaponAccessoryFactory _weaponFactory;

        public BigFuckingGunWeapon(string name, IWeaponAccessoryFactory weaponFactory) : base(name)
        {
            _weaponFactory = weaponFactory;
        }

        public override void Prepare()
        {
            Ammo = _weaponFactory.CreateAmmo();
            Barrel = _weaponFactory.CreateBarrel();
            Bayonet = _weaponFactory.CreateBayonet();
            Butt = _weaponFactory.CreateButt();
            Scope = _weaponFactory.CreateScope();
            Silencer = _weaponFactory.CreateSilencer();
            Stock = _weaponFactory.CreateStock();
            UnderBarrel = _weaponFactory.CreateUnderBarrel();
        }
    }
```
This is type of weapon that called BFG and this weapon consist from all parts described above. So, for every needed team we create weapon's parts based on own factory.

So, what is the similar thing with this and **Template Method pattern** - the main method for creation weapon can consist from methods CreateAmmo(),  CreateBarrel(), CreateBayonet() and etc. It is like algorithm, but without workflow.

Also, if we want to create new type of weapon, that consists only of ammo, butt, stock and barrel - we should create new class that will create weapon only with these parts. So, we will write duplicate code. And also, client code that works with *Weapon.cs* and print full information about weapon should always check whether weapon have weapon's part or not. So we can have many conditions in client code:
```cs
            if (Ammo != null)
            {
                string ammoMessage = string.Format("Ammo: {0}", Ammo.GetName());
                Console.WriteLine(ammoMessage);
            }
            if (Barrel != null)
            {
                string ammoMessage = string.Format("Barrel: {0}", Barrel.GetName());
                Console.WriteLine(ammoMessage);
            }
            if (Bayonet != null)
            {
                string ammoMessage = string.Format("Bayonet: {0}", Bayonet.GetName());
                Console.WriteLine(ammoMessage);
            }
            if (Butt != null)
            {
                string ammoMessage = string.Format("Butt: {0}", Butt.GetName());
                Console.WriteLine(ammoMessage);
            }

            .... and etc. ....
``` 
What we want to do is - re-implement this logic for creating weapons using **Template Method**. We want to determine algorithm for creating weapon, select constant steps and steps that depend on certain descendants. So, constant steps will be implemented in base class, specific steps will be implemented in descendants, and descendants will even decide which steps will be executed and which not.

**Template Method**

The Template Method defines the steps of an algorithm and allows subclasses to provide the implementation for one or more steps.

Template method serves as a template for an algorithm, in our case, an algorithm for creating weapon from different parts. In the template, each step of the algorithm is represented by a method. Some methods are handled  by this class and some are handled by the subclass. The methods that need to be supplied by a subclass are declared abstract.

In our example we have abstract class **WeaponBase.cs** that contains **template method - CreateWeapon()**. Let's see on part of this class:
```cs
    public abstract class WeaponBase
    {
        public string Name { get; }

        protected WeaponBase(string name)
        {
            Name = name;
        }

        public void CreateWeapon()
        {
            CreateStock();
            CreateBarrel();
            JoinBarrelToStock();
            if (HasUnderBarrel())
            {
                CreateUnderBarrel();
                JoinUnderBarrelToBarrel();
            }
            if (HasScope())
            {
                CreateScope();
                JoinScopeToStock();
            }
            CreateAmmo();
            LoadAmmo();
        }

        ... other part ....
```
This class is **not a virtual** because we don't want our subclasses to be able to override this method and change order of steps. Only CreateWeapon() knows and controls the steps of algorithm.

Some of the algorithm methods/steps base class represents itself (JoinBarrelToStock(), LoadAmmo(), JoinUnderBarrelToBarrel(), JoinScopeToStock()), but for some steps relies on descendants (CreateStock(), CreateBarrel(), CreateAmmo(), CreateUnderBarrel(), CreateScope()).

Also, you can see methods HasUnderBarrel() and HasScope(). There are **hooks**. A hook is a method that is declared in the abstract class, but only given an empty or default implementation. This gives subclass the ability to "hook into" the algorithm at various points, if they wish; a subclcass is also free to ignore the hook.

Lets see on the other part of the class:
```cs
 protected abstract void CreateStock();
        protected abstract void CreateBarrel();
        protected abstract void CreateAmmo();
        protected abstract void CreateUnderBarrel();
        protected abstract void CreateScope();

        protected virtual bool HasUnderBarrel()
        {
            return true;
        }

        protected virtual bool HasScope()
        {
            return true;
        }

        private void JoinBarrelToStock()
        {
            Console.WriteLine("Join barrel to stock...");
        }

        private void LoadAmmo()
        {
            Console.WriteLine("Load ammo to weapon...");
        }

        private void JoinUnderBarrelToBarrel()
        {
            Console.WriteLine("Join underbarrel to barrel...");
        }

        private void JoinScopeToStock()
        {
            Console.WriteLine("Join scope to stock...");
        }
    }
```
So, as you can see our hooks represent a default behavior - create a scope and under barrel, but descendants have a chance to control this steps.

And finally, code of concrete descendant:
```cs
    public class HeavyAlienGun : WeaponBase
    {
        public HeavyAlienGun(string name) : base(name)
        {

        }

        protected override void CreateStock()
        {
            Console.WriteLine("Create Adamant Stock");
        }

        protected override void CreateBarrel()
        {
            Console.WriteLine("Create long diamond barrel");
        }

        protected override void CreateAmmo()
        {
            Console.WriteLine("Create Plasma Ammo");
        }

        protected override void CreateUnderBarrel()
        {
            Console.WriteLine("Create Laser Under Barrel");
        }

        protected override void CreateScope()
        {
            Console.WriteLine("Create Laser Scope");
        }

        protected override bool HasScope()
        {
            var message = string.Format("Add a scope to {0}? (Y/N)", Name);
            var answer = AskUserYesOrNo(message);

            return answer;
        }

        protected override bool HasUnderBarrel()
        {
            var message = string.Format("Add an under barrel to {0}? (Y/N)", Name);
            var answer = AskUserYesOrNo(message);

            return answer;
        }

        private bool AskUserYesOrNo(string questionMessage)
        {
            Console.WriteLine(questionMessage);
            var answer = Console.ReadKey();
            Console.WriteLine();

            return answer.KeyChar == 'y';
        }
    }
```

**Benefits of using Template method:**
* A class with template method has the algorithm and protect it. 
* A class with template method maximizes reuse amoung the subclasses.
* The algorithm lives in one place and code changes only need to be made there.
* The Template Method version provides a framework that other classes can be plugged into. New descendants(new weapons in our example) only need to implement a couple of methods.
* A class with template method concentrates knowledge about the algorithm and relies on subclasses to provide complete implementations.

# 11. Iterator

![Iterator](http://risovach.ru/upload/2015/04/mem/bolo-yeng_78420444_orig_.jpg)

In this example we want to create a common directory for a city. We know that every district have own directory. But all of these directories has own implementation. Our goals are create single system where we can use all of these districts' directories without changes in existing systems (because all districts will still use their own implementations).

Let's be more specifically. In our example we have 2 catalogs from 2 districts: **CentralDistrictCatalog** and **SouthernDistrictCatalog**. Each of these catalog stores information about buildings in district. **But**, CentralDistrictCatalog uses **List** collection for storing information, SouthernDistrictCatalog uses **Dictionary** collection. It is a little problem, because we need to create a single and uniform way for manipulation of catalog's elements without depending of collection implementation.

For resolving this issue we will use **Iterator** pattern. The Iterator pattern allows traversal of elements of an aggregate without exposing the underlying implementation. 

Our IIterator.cs interface:
```cs
    public interface IIterator
    {
        bool HasNext();
        object Next();
    }
```
This very simple interface allow us to work with any collections without worry about implementation.

For supporting iterator out catalog should inherit common interface:
```cs
    public interface IDistrictCatalog
    {
        IIterator CreateIterator();
        string GetDistrictName();
    }
```
The main method in this interface - **IIterator CreateIterator()**. It means that our districts' catalogs should know how to create **special object** - iterator - which will know how to work with district's catalog collection.

Central District uses **List** collection and store information like in simple array.

Southern District uses **Dictionary** collection and store each street name as a **key** and building on this street as a **value**.

So, iterator for each of these district's catalog will know how to get **next** element: first - how to get from List and the second how to get from Dictionary.

**CentralDistrictIterator.cs:**
```cs
    public class CentralDistrictIterator : IIterator
    {
        private readonly List<Building> _centralDistrictBuildings;
        private int _position;

        public CentralDistrictIterator(List<Building> centralDistrictBuildings)
        {
            _centralDistrictBuildings = centralDistrictBuildings;
        }
        public bool HasNext()
        {
            return _position <= _centralDistrictBuildings.Count - 1;
        }

        public object Next()
        {
            var building = _centralDistrictBuildings[_position];
            _position++;
            return building;
        }
    }
```

**SouthernDistrictIterator.cs:**
```cs
    public class SouthernDistrictIterator : IIterator
    {
        private readonly Dictionary<string, IList<Building>> _southenDistrictBuildings;
        private int _streetPosition;
        private int _buildingPosition;

        public SouthernDistrictIterator(Dictionary<string, IList<Building>> buildings)
        {
            _southenDistrictBuildings = buildings;
        }

        public bool HasNext()
        {
            if (_streetPosition <= _southenDistrictBuildings.Keys.Count - 1)
            {
                var streetName = _southenDistrictBuildings.Keys.ElementAt(_streetPosition);
                return _buildingPosition <= _southenDistrictBuildings[streetName].Count - 1 ||
                       _streetPosition != _southenDistrictBuildings.Keys.Count - 1;
            }

            return false;
        }

        public object Next()
        {
            var streetName = _southenDistrictBuildings.Keys.ElementAt(_streetPosition);
            var building = _southenDistrictBuildings[streetName][_buildingPosition];

            if (_buildingPosition != _southenDistrictBuildings[streetName].Count - 1)
            {
                _buildingPosition++;
            }
            else
            {
                _buildingPosition = 0;
                _streetPosition++;
            }

            return building;
        }
    }
```

Now all ready for creating our city catalog. City catalog is our **client code** that will work with every districts' catalogs.

This is a full code of our CityCatalog.cs:
```cs
    public class CityCatalog
    {
        private readonly IList<IDistrictCatalog> _districtCatalogs;
        
        public string CityName { get; }

        public CityCatalog(string cityName, IList<IDistrictCatalog> districtCatalogs)
        {
            CityName = cityName;
            _districtCatalogs = districtCatalogs;
        }

        public void PrintCityCatalog()
        {
            var cityMessage = string.Format("== {0} ==", CityName);
            Console.WriteLine(cityMessage);

            foreach (var district in _districtCatalogs)
            {
                var districtMessage = string.Format("***{0}", district.GetDistrictName());
                Console.WriteLine(districtMessage);

                var districtIterator = district.CreateIterator();
                PrintCityCatalog(districtIterator);
            }
        }

        private void PrintCityCatalog(IIterator iterator)
        {
            while (iterator.HasNext())
            {
                var building = (Building)iterator.Next();

                var buildingMessage = string.Format("{0}, {1}, {2}", building.StreetName, building.BuildingNumber, building.BuildingType);
                Console.WriteLine(buildingMessage);
            }
        }
    }
```

1. Our City Catalog doesn't implement IDistrictCatalog interface, because it is our client part.
1. City catalog have collection that will store any district's catalog with own implementation for working with district's collection.
```cs
private readonly IList<IDistrictCatalog> _districtCatalogs;
```
1. For printing information from district our city catalog will getting an **iterator** from every district and will getting each next element from this iterator.
```cs
        public void PrintCityCatalog()
        {
            var cityMessage = string.Format("== {0} ==", CityName);
            Console.WriteLine(cityMessage);

            foreach (var district in _districtCatalogs)
            {
                var districtMessage = string.Format("***{0}", district.GetDistrictName());
                Console.WriteLine(districtMessage);

                var districtIterator = district.CreateIterator();
                PrintCityCatalog(districtIterator);
            }
        }

        private void PrintCityCatalog(IIterator iterator)
        {
            while (iterator.HasNext())
            {
                var building = (Building)iterator.Next();

                var buildingMessage = string.Format("{0}, {1}, {2}", building.StreetName, building.BuildingNumber, building.BuildingType);
                Console.WriteLine(buildingMessage);
            }
        }
```

**Benefits of using Iterator:**
* Uniform way of accessing the elements of all our aggregate objects allow to write polymorphic code that works with **any** of these aggregates.
* Iterator pattern takes the responsibility of traversing elements and gives that responsibility to the iterator object, not the aggregate object. This not only keeps the aggregate interface and implementation simpler, it removes the responsibility for iteration from the aggregate and keeps the aggregate focused on the things it should be focused on (managing a collection of objects), not on iteration.
* We need only one loop that polymorphically handles any collection of items as long as it implements IIterator.

# 12. Composite
![Composite](http://www.lifesecrets.in.ua/images/site/family/relationships-girls-and-guys/240-02-all-men-the-same.jpg)

In this example we will use some models from previous example. Last time we created a universal city catalog that contains information about districts and buildings. But catalog is not so modern thing, now all people use map. It is more simple way for finding what you need. 

So, in this example we want to create a structure for our future map of a city. Our map will support the great invention of mankind in map applications - scaling map with 2 fingers! How it will work? We want to show on our map city object. After scaling - show districts on the map. After scaling again - show street and then - building on this street. Because it is tree structure.

So, we want that our map will be able work with city, district, street and building object equally. But in our system these objects have different types. **So, how we can implement this tree structure and provide a way to work with different types equally? Maybe with Composite pattern? Maybe yes!**

**Composite - allow us to compose objects into tree structures to represent part-whole hierarchies. Composite lets clients treat individual objects and compositions of objects uniformly.**

Let's start from our models: **Building.cs**, **Street.cs**, **District.cs**, **City.cs**. All of these models have their own properties. For example:

Building:
```cs
public int BuildingNumber { get; }
public BuildingType BuildingType { get; }
```
Street:
```cs
public string StreetName { get; }
public StreetType StreetType { get; }
```
District:
```cs
public int DistrictCode { get; }
public string DistrictName { get; }
```
For making these models tree structure and use all of these models uniformly we should create special interface:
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
And let's create base class for our models that will provide base implementation for some properties and functions:
```cs
    public abstract class MapComponent : IMapComponent
    {
        public virtual string Name { get; }
        public virtual int Code { get; }
        public virtual string Type { get; }
        public virtual int Number { get; }

        public abstract void Show();
        public virtual IMapComponent FindChildByName(string name)
        {
            throw new System.NotImplementedException();
        }

        public virtual void AddComponent(IMapComponent component)
        {
            throw new System.NotImplementedException();
        }
    }
```
Some points about this base class:
1. This class is abstract, because we don't need to create objects of this class. Our models will inherit him and we will create objects of our models.

1. We have properties Name, Code, Type, Number for represent some properties of our models. These properties are **virtual**, because not all of our models needs these properties. So, models can override only those properties, that they need. For example, **Building** needs only fields Number (for representing BuildingNumder) and Type (for representing BuildingType), **District** needs only fields Name (for representing DistrictName) and Code (for representing DistrictCode). If model doesn't needs some fields, it can doesn't override them and use base implementation.

1. We have **abstract method Show()**, because only descendants should know how they should be rendered.

1. Methods **AddComponent** and **FindChildByName** needed for models that represent composites. In our case there are _Street_, _District_, _City_. _Building_ doesn't implement these methods, so this class will use base implementation.

And that how will look our models that inherit **MapComponent** base class:

**Building**
```cs
    public enum BuildingType
    {
        Residential,
        Educational,
        Government,
        Industrial,
        Military,
        Religious
    }

    public class Building : MapComponent
    {
        public int BuildingNumber { get; }
        public BuildingType BuildingType { get; }
        public override int Number => BuildingNumber;
        public override string Type => BuildingType.ToString();

        public Building(int buildingNumber, BuildingType buildingType)
        {
            BuildingNumber = buildingNumber;
            BuildingType = buildingType;
        }

        public override void Show()
        {
            var buildingMessage = string.Format("Building number #{0}, Type - {1}", BuildingNumber, BuildingType);
            Console.WriteLine(buildingMessage);
        }
    }
```
**Street**:
```cs
    public class City : MapComponent
    {
        private readonly List<IMapComponent> _cityComponents;

        public override string Name { get; }

        public City(string cityName)
        {
            Name = cityName;
            _cityComponents = new List<IMapComponent>();
        }

        public override void Show()
        {
            var cityMessage = string.Format("$$$ City: {0}$$$", Name);
            Console.WriteLine(cityMessage);
            Console.WriteLine();

            foreach (var cityComponent in _cityComponents)
            {
                cityComponent.Show();
            }
        }

        public override void AddComponent(IMapComponent component)
        {
            _cityComponents.Add(component);
        }

        public override IMapComponent FindChildByName(string name)
        {
            var cityComponent = _cityComponents.FirstOrDefault(c => c.Name == name);

            if (cityComponent == null)
            {
                foreach (var child in _cityComponents)
                {
                    cityComponent = child.FindChildByName(name);

                    if (cityComponent != null)
                        break;
                }
            }

            return cityComponent;
        }
    }
```
Street have inner collection for storing districts and methods for adding new district in collection and finding by name. 

In method **FindChildByName** city calls the same method of elements from own collections in case when necessary name was not find in district collection. It allow us to search by name district and streets.

And this is how we can use this code on a client side:
```cs
            var cityRepository = new CityMapComponentRepository();
            var city = cityRepository.GetCity();
            city.Show();
```
```cs
            var cityComponent = city.FindChildByName("Ghostbusters");
            Console.WriteLine("Search result :");
            if (cityComponent == null)
            {
                Console.WriteLine("Not found any elements");
            }
            else
            {
                cityComponent.Show();
            }
```
We just need to get root element (city) and call Show() method for printing a whole hierarchy of city-districts-streets-buildings. And call FindChildByName(string name) for getting necessary node.

**Benefits of using Composite:**
* The Composite pattern allows us to build structures of objects in the form of trees that contain both compositions of objects and individual objects as nodes.
* Using a composite structure we can apply the same operations over both composites and individual objects. It means that we can ignore the differences between compositions of objects and individual objects.

# 13. State

![State](http://www.imageup.ru/img45/2582158/usualstate.jpg)

In this example we have created a very simple game - **"Shooting Range! Shoot into invisible ducks"**. You can shoot into invisible ducks by pressing buttons on your keyboard.

Settings:
Spacebar - Shot :boom:
R - Reload

But not all so easy. Our weapon have 3 states:
* **Loaded** - we a ready for shooting, we have ammo.
* **Unloaded** - we don't have ammo and can't shoot.
* **Overheated** - our weapon too hot and we can't shoot or reload it. So we need to wait about 10 second and let it cool. It is looks something like this:

![Overheated](https://pp.vk.me/c635100/v635100062/a544/fdn-IA2m4q0.jpg)

So, our weapon can do 3 things:
* Shoot
* Reload
* Cool

In my super modern diagram maker I prepared **State diagram** for showing how weapon changes own state:
![Diagram](http://www.imageup.ru/img45/2582184/hx3vqge4ycg.jpg)

**State pattern allow an object to alter its behavior when its internal state changes. The object will appear to change its class.**

For our purposes we have created interface that contains all methods that our states should handle:
```cs
    public interface IWeaponState
    {
        void Shot();
        void Reload();
        void Cool();
    }
```
And also we have implemented **base class** that will inherit this interface:
```cs
    public abstract class WeaponState : IWeaponState
    {
        protected Weapon Weapon { get; }

        protected WeaponState(Weapon weapon)
        {
            Weapon = weapon;
        }

        public abstract void Shot();
        public abstract void Reload();
        public abstract void Cool();
    }
```

For each our state we should create class that will provide implementations for our methods. Because, for example, if a weapon in "Loaded" state it can shoot and reload. If a weapon in "Overheated" state it can't shoot and can't be reloaded.

But at first, lets look at our main class:
```cs
    public class Weapon
    {
        public int MaxAmmo { get; }
        public int ShotsLimit { get; }
        public IWeaponState LoadedState { get; }
        public IWeaponState UnloadedState { get; }
        public IWeaponState OverheatedState { get; }

        public int CurrentAmmo { get; set; }
        public IWeaponState CurrentState { get; set; }
        public int ShotsLeftBeforeOverheated { get; set; }

        public Weapon(int maxAmmo, int shotsLimit)
        {
            MaxAmmo = CurrentAmmo = maxAmmo;
            ShotsLimit = ShotsLeftBeforeOverheated = shotsLimit;

            LoadedState = new LoadedState(this);
            UnloadedState = new UnloadedState(this);
            OverheatedState = new OverheatedState(this);

            CurrentState = LoadedState;
        }

        public void Shot()
        {
            CurrentState.Shot();
        }

        public void Reload()
        {
            CurrentState.Reload();
        }
        
    }
```
All methods delegate calls to current state object, because **only state object knows about right weapon behavior in current state.**

And our states:

**Unloaded:**
```cs
    public class UnloadedState : WeaponState
    {
        public UnloadedState(Weapon weapon) : base(weapon)
        {
        }
        public override void Shot()
        {
            Console.WriteLine("You can't shot! You don't have ammo!");
        }

        public override void Reload()
        {
            Weapon.CurrentAmmo = Weapon.MaxAmmo;
            Weapon.CurrentState = Weapon.LoadedState;

            var message = $"Ammo have been restored! (Current ammo: {Weapon.CurrentAmmo})";
            Console.WriteLine(message);
        }

        public override void Cool()
        {
            Console.WriteLine("Your weapon doesn't need cooling");
        }
    }
```

**Loaded:**
```cs
    public class LoadedState : WeaponState
    {
        public LoadedState(Weapon weapon) : base(weapon)
        {

        }

        public override void Shot()
        {
            if (Weapon.CurrentAmmo > 0)
            {
                if (Weapon.ShotsLeftBeforeOverheated > 0 && Weapon.ShotsLeftBeforeOverheated <= Weapon.ShotsLimit)
                {
                    Weapon.CurrentAmmo--;
                    Weapon.ShotsLeftBeforeOverheated--;

                    var message = $"Boom! (Current ammo: {Weapon.CurrentAmmo})";
                    Console.WriteLine(message);
                }
                else
                {
                    Weapon.CurrentState = Weapon.OverheatedState;
                    Console.WriteLine("Weapon is overheated!");
                    Weapon.CurrentState.Cool();
                }
            }
            else
            {
                Weapon.CurrentState = Weapon.UnloadedState;
                Console.WriteLine("Run out of ammo!");
            }
        }

        public override void Reload()
        {
            if (Weapon.CurrentAmmo < Weapon.MaxAmmo)
            {
                Weapon.CurrentAmmo = Weapon.MaxAmmo;

                var message = $"Ammo have been restored! (Current ammo: {Weapon.CurrentAmmo})";
                Console.WriteLine(message);
            }
            else
            {
                Console.WriteLine("Your ammo is already full!");
            }
        }

        public override void Cool()
        {
            Console.WriteLine("Your weapon doesn't need cooling");
        }
```

**Overheated:**
```cs
    public class OverheatedState : WeaponState
    {
        private DateTime _dueTime;

        public OverheatedState(Weapon weapon) : base(weapon)
        {
        }

        public override void Shot()
        {
            var timeForWaiting = (_dueTime - DateTime.Now).TotalSeconds;
            var message = $"You can't shot! Your weapon is overheated! Wait {timeForWaiting} more seconds!";

            Console.WriteLine(message);
        }

        public override void Reload()
        {
            var timeForWaiting = (_dueTime - DateTime.Now).TotalSeconds;
            var message = $"You can't shot! Your weapon is overheated and too hot! Wait {timeForWaiting} more seconds!";

            Console.WriteLine(message);
        }

        public override void Cool()
        {
            //Change state only after 10 seconds were passed
            SetTimer(10000);
        }

        private void SetTimer(double millisecondsInterval)
        {
            var timer = new Timer(millisecondsInterval);

            timer.Elapsed += OnTimedEvent;
            _dueTime = DateTime.Now.AddMilliseconds(millisecondsInterval);
            timer.Start();
        }

        private void OnTimedEvent(Object source, ElapsedEventArgs e)
        {
            Weapon.CurrentState = Weapon.CurrentAmmo > 0
                ? Weapon.LoadedState
                : Weapon.UnloadedState;

            Weapon.ShotsLeftBeforeOverheated = Weapon.ShotsLimit;

            var timer = (Timer)source;
            timer.Stop();
            timer.Dispose();
        }
    }
```

Lets look at the example with "Overheated" state as the most interesting. When a weapon in "Overheated" state we can't shoot and reload and should wait about 10 seconds while the weapon is cooling, so we just show a message that we can't do shot/reload and show **remaining time**.

The most interesting method is **Cool()**. It starts a timer for 10 seconds. During this period of time we emulate cooling. When 10 seconds pass we should change current state on Loaded or Unloaded, based on availability of ammo.

**Benefits of using State:**
* Implement polymorphic behavior is clearly visible.
* It’s very easy to add more states for additional behavior.
* Making our code more robust, easily maintainable and flexible. 
* Helps in avoiding if-else or switch-case conditional logic in this scenario.