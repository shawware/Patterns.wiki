# Build

The package `patterns.build` contains a small project to investigate the [Creational Patterns](http://en.wikipedia.org/wiki/Creational_pattern), primarily [_Abstract Factory_](http://en.wikipedia.org/wiki/Abstract_factory_pattern) and [_Factory Method_](http://en.wikipedia.org/wiki/Factory_method_pattern). The primary classes are exercised by unit tests.

## Foundation

In order to exercise some factory classes some entities were required. I chose to develop a conceit based around [Ingress](https://www.ingress.com) - a game that has caught my fancy. The code I developed does not properly follow Ingress game rules. However the entities, levels and types will be familiar. I focused on a player's inventory and a couple of the items that can held in the inventory, namely mods and weapons.

Broadly speaking, the _Abstract Factory_ and _Factory Method_ patterns both concrete implementations of abstract base classes and client code that depends only on the base classes. The concrete classes differ in some key way that is independent of the base classes. In my example, this difference is an entity's faction. As such, every entity belongs to one of the game's two factions: the Enlightened or the Resistance. However the factories deal only with interfaces that are independent of faction.

### Common Classes

There are several classes, interfaces and enumerations that are used in each of the patterns. They are:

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
  * `Entity` - abstract definition of a `IEntity`
  * `Mod` - definition of a Mod
  * `Weapon` - definition of a Weapon
  * `Inventory` - defines a class for holding a player's inventory, ie. set of entities

Note: the factory create methods do not permit the injection of an entity's faction. So although the entities implement `IFaction` they do so only as an aid to testing. The system could manage with this interface.

## Patterns

### Singleton
### Abstract Factory
### Factory Method