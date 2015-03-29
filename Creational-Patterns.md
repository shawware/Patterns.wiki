# Build

The package `patterns.build` contains a small project to investigate the [Creational Patterns](http://en.wikipedia.org/wiki/Creational_pattern), primarily [_Abstract Factory_](http://en.wikipedia.org/wiki/Abstract_factory_pattern) and [_Factory Method_](http://en.wikipedia.org/wiki/Factory_method_pattern). The primary classes are exercised by unit tests.

## Foundation

In order to exercise example factory classes some entities were required. I developed a conceit based around [Ingress](https://www.ingress.com) - a game that has caught my fancy. The code I developed does not properly follow Ingress game rules. However the factions, entities, levels and types will be familiar. I focused on a player's inventory and a couple of the items that can held in the inventory, namely mods and weapons.

Broadly speaking, the _Abstract Factory_ and _Factory Method_ patterns both make use of concrete implementations of abstract base classes and client code that depends only on the base classes. The concrete classes differ in some key way that is independent of the base classes. In my example, this difference is an entity's faction. As such, every entity belongs to one of the game's two factions: the Enlightened or the Resistance. However the factories deal only with interfaces that are independent of faction.

### Common Classes

There are several enumerations, interfaces and classes that are used in each of the patterns. They are:

* Enumerations
  * `Faction` - the game's factions
  * `ModType` - the various types of Mods
  * `WeaponType` - the various types of Weapons
* Interfaces
  * `IElement` - the most basic functionality - has a `Faction`
  * `IEntity` - an entity with a level
  * `IMod` - the Mod entity - has a `ModType`
  * `IWeapon` - the Weapon entity - has a `WeaponType`
* Classes
  * `Element` - abstract definition of `IElement`
  * `Entity` - abstract definition of `IEntity`
  * `Mod` - definition of a Mod
  * `Weapon` - definition of a Weapon
  * `Inventory` - defines a class for holding a player's inventory, ie. set of entities

Note: the factory create methods do not permit the injection of an entity's faction. So although the entities implement `IFaction` they do so only as an aid to testing. The system could manage without this interface.

### Packages

Classes that are common to all patterns are defined in the `patterns.build` package. Classes that belong to the concrete implementations of the different types of factories are defined in a package corresponding to their faction, ie. `patterns.build.enlightened` and `patterns.build.resistance.`

## Patterns

### Abstract Factory

The _Abstract Factory_ pattern provides an interface for creating families of related objects without specifying their concrete classes (GoF). This seems the most natural way to implement an Inventory of entities. The entities are related in that they all belong to the game. The key difference (by design) is which faction they belong to. An Inventory operates in the same way regardless of the faction of the entities it holds (even if an entity of the same level and type might operate quite differently depending on its faction). We also wish to ensure that a particular instance of an Inventory only contains entities from the one faction.

The interfaces and classes that implement this pattern are:

* IEntityFactory - defines the _Abstract Factory_ interface
* EnlightenedEntityFactory - the concrete implementation of the _Abstract Factory_ for the Enlightened
* ResistanceEntityFactory - the concrete implementation of the _Abstract Factory_ for the Resistance

The two concrete factories are tested in an identical fashion. An Inventory of the same faction is created and entities added to it and verified. The entities are created using the _Abstract Factory_ interface so that the concrete implementation is hidden (as per the pattern).

### Factory Method
### Singleton

The [_Singleton_](http://en.wikipedia.org/wiki/Singleton_pattern) is one of the simplest patterns. The concrete implementations of the _Abstract Factory_ and the Inventory _Factory Method_ patterns are also _Singletons_ as this is common (as one factory is typically required per program execution).