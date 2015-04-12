# Build

The package `patterns.build` contains a small project to investigate [Creational Patterns](http://en.wikipedia.org/wiki/Creational_pattern), primarily [_Abstract Factory_](http://en.wikipedia.org/wiki/Abstract_factory_pattern) and [_Factory Method_](http://en.wikipedia.org/wiki/Factory_method_pattern). The primary classes are exercised by unit tests.

## Foundation

In order to exercise example factories some entities were required. I developed a conceit based around [Ingress](https://www.ingress.com) - a game that has caught my fancy. The code I developed does not properly follow Ingress game rules. However the factions, entities, levels and types will be familiar. I focused on a player's inventory and a few of the items that can held in the inventory. Initially this was mods and weapons. I added resonator later to investigate the cost of adding a new entity.

Broadly speaking, the _Abstract Factory_ and _Factory Method_ patterns both make use of concrete implementations of abstract base classes and client code that depends only on the base classes. The concrete classes differ in some key way that is independent of the base classes. In my example, this difference is an entity's faction. As such, every entity belongs to one of the game's two factions: the Enlightened or the Resistance. However the factories deal only with interfaces that are independent of faction.

### Common Classes

There are several enumerations, interfaces and classes that are used in each of the patterns. They are:

* Enumerations
  * `Faction` - the game's factions
  * `ModType` - the various types of Mods
  * `WeaponType` - the various types of Weapons
* Interfaces
  * `IElement` - the most basic functionality - has a `Faction` (see note below)
  * `IEntity` - an entity with a level
  * `IMod` - the Mod entity - has a `ModType`
  * `IResonator` - the Resonator entity
  * `IWeapon` - the Weapon entity - has a `WeaponType`
* Abstract Classes
  * `Element` - abstract implementation of `IElement`
  * `Entity` - abstract implementation of `IEntity`
  * `Mod` - abstract definition of a Mod - implements `IMod`
  * `Resonator` - abstract definition of a Resonator - implements `IResonator`
  * `Weapon` - abstract definition of a Weapon - implements `IWeapon`
* Concrete Classes
  * `Inventory` - defines a class for holding a player's inventory, ie. set of entities
  * `EMod` - concrete definition of an Enlightened Mod
  * `EResonator` - concrete definition of an Enlightened Resonator
  * `EWeapon` - concrete definition of an Enlightened Weapon
  * `RMod` - concrete definition of a Resistance Mod
  * `RResonator` - concrete definition of an Resistance Resonator
  * `RWeapon` - concrete definition of a Resistance Weapon

Note: the factory create methods do not permit the injection of an entity's faction. So although the entities implement `IFaction` they do so only as an aid to testing. The system could manage without this interface.

### Common Creation Methods

Each instance of each pattern uses the same method definitions (replicated within each pattern). They are:

* `IMod createMod(int level, ModType type)`
* `IResonator createResonator(final int level)`
* `IWeapon createWeapon(final int level, final WeaponType type)`

Ordinarily you would not find this duplication within a project as only one pattern would be in use.

### Packages

Classes that are common to all patterns are defined in the `patterns.build` package. These are typically interfaces and abstract classes (although there are a couple of concrete classes related to the Inventory). Classes that belong to the concrete implementations of the different types of factories are defined in a package corresponding to their faction, ie. `patterns.build.enlightened` and `patterns.build.resistance.` These are all concrete classes.

## Patterns

### Abstract Factory

The _Abstract Factory_ pattern provides an interface for creating families of related objects without specifying their concrete classes (GoF). This seems the most natural way to implement an Inventory of entities. The entities are related in that they all belong to the game. The key difference (by design) is which faction they belong to. An Inventory operates in the same way regardless of the faction of the entities it holds (even if an entity of the same level and type might operate quite differently depending on its faction). We also wish to ensure that a particular instance of an Inventory only contains entities from a single faction.

The interfaces and classes that implement this pattern are:

* `IEntityFactory` - defines the _Abstract Factory_ interface
* `EnlightenedEntityFactory` - the concrete implementation of the _Abstract Factory_ for the Enlightened
* `ResistanceEntityFactory` - the concrete implementation of the _Abstract Factory_ for the Resistance

The two concrete factories are tested in an identical fashion. An Inventory of the same faction is created and entities added to it and verified. The entities are created using the _Abstract Factory_ interface so that the concrete implementation is hidden (as per the pattern).

### Factory Method

A _Factory Method_ defines an interface for creating an object and lets subclasses decide which class to instantiate (GoF). There are two instances of this pattern in this project.

#### By Entity

In this instance, a separate _Factory Method_ is defined for each entity. This entails an interface, an abstract class and a concrete class per faction for each entity.

* Interfaces
  * `IModFactory` - defines the Mod _Factory Method_
  * `IResonatorFactory` - defines the Resonator _Factory Method_
  * `IWeaponFactory` - defines the Weapon _Factory Method_
* Abstract Classes
  * `AbstractModFactory` - abstract the common parts of the concrete implementations of `IModFactory`
  * `AbstractResonatorFactory` - abstract the common parts of the concrete implementations of `IResonatorFactory`
  * `AbstractWeaponFactory` - abstract the common parts of the concrete implementations of `IWeaponFactory`
* Concrete Classes
  * `EnlightenedModFactory` - concrete implementation of `IModFactory` for the Enlightened
  * `EnlightenedResonatorFactory` - concrete implementation of `IResonatorFactory` for the Enlightened
  * `EnlightenedWeaponFactory` - concrete implementation of `IWeaponFactory` for the Enlightened
  * `ResistanceModFactory` - concrete implementation of `IModFactory` for the Resistance
  * `ResistanceResonatorFactory` - concrete implementation of `IResonatorFactory` for the Resistance
  * `ResistanceWeaponFactory` - concrete implementation of `IWeaponFactory` for the Resistance

The two triplets of concrete factories are tested in an identical fashion. As with the _Abstract Factory_, an Inventory of the same faction is created and entities added to it and verified. The entities are created using the _Factory Method_ interfaces so that the concrete implementation is hidden (as per the pattern).

#### By Inventory

In this instance, a single separate _Factory Method_ is defined for building an Inventory from a list of Instructions. This entails only one interface, abstract class and concrete class per faction. The Inventory is built using a [_Template Method_](http://en.wikipedia.org/wiki/Template_method_pattern).

* Interfaces
  * `IInventoryFactory` - defines the Inventory _Factory Method_
* Abstract Classes
  * `AbstractInventoryFactory` - abstract the common parts of the concrete implementations of `IInventoryFactory`
* Concrete Classes
  * `Instruction` - specifies an entity to add to the Inventory
  * `EnlightenedInventoryFactory` - concrete implementation of `IInventoryFactory` for the Enlightened
  * `ResistanceInventoryFactory` - concrete implementation of `IInventoryFactory` for the Resistance

The two concrete factories are tested in an identical fashion. An Inventory of each faction is built from the same set of Instructions and verified. The entities are created using _Template Method_ on the  _Factory Method_ interface so that the concrete implementation is hidden (as per the pattern).

### Singleton

The [_Singleton_](http://en.wikipedia.org/wiki/Singleton_pattern) is one of the simplest patterns. The concrete implementations of the _Abstract Factory_ and the Inventory _Factory Method_ patterns are implemented as _Singletons_ as this is common (as one factory is typically required per program execution).

## Comparison

### Adding A New Entity

Adding a new type of entity (Resonator) was straight-forward for each pattern. The template for all of the code was already present and it was a simple matter of cut-and-paste and edit.

The impact of a new entity was different however. In _Factory Method_ by entity the existing classes were basically unchanged. Therefore the separate concrete implementations could be updated independently. In _Abstract Factory_ and _Factory Method_ with _Template Method_, the existing framework of classes all had to be modified. Both concrete implementations needed to be updated simultaneously.

The addition of a new entity type resulted in eight (8) new classes and changes to ten (10). Four (4) of the new classes and four (4) of the modified classes were common to all three factory patterns in use.

_Factory Method_ by entity required the other four (4) new classes, while _Abstract Factory_ and _Factory Method_ with _Template Method_ required modifications to three (3) classes each. The modifications were similar in each instance and involved less code than the new classes.

### Pattern Selection

I found it quite difficult to understand the _Factory Method_ pattern. I could not see the point or even the distinction from _Abstract Factory_. Despite the descriptions in the GoF, it seems to me that both patterns defer instantiation to subclasses. In each case, the factory is used via its interface to shield the client programmer from concrete classes.

_Abstract Factory_ and _Factory Method_ by entity are essentially _dumb_ factories. They simply create and return an object with no other added value (eg. business logic). In both cases, the client programmer writes the code to do something useful with the created objects. _Abstract Factory_ seems more useful in this instance given the simplicity of a single factory class.

_Abstract Factory_ by _Template Method_ is a _smart_ factory. It does not just create objects and adds value (in our case by the rules/code for building an Inventory). It would appear to lend itself more to the development of a framework.

Choosing a factory pattern may prove difficult during design when the overall system is not yet well understood. Indeed, the GoF speak of creational patterns evolving from one to the other as a system develops.

For mine, if you need a way to separate out instantiation go for _Abstract Factory_. If, on the other hand, you are building a framework with embedded logic, then _Factory Method_ (with a _Template Method_) is probably the way to go. Certainly, I would try and avoid the class explosion of _Factory Method_ (with a factory per entity) if the number of entities is likely to grow.