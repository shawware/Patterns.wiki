# The Design Patterns Project

## Overview

This project is a discussion about _Design Patterns_ based around examples implemented in [Java](https://java.com). It aims to examine the characteristics of key patterns and the trade-offs involved in their use.

## CVI

The package `patterns.cvi` contains a small project to investigate the [_Composite_](http://en.wikipedia.org/wiki/Composite_pattern) (C), [_Visitor_](http://en.wikipedia.org/wiki/Visitor_pattern) (V) and [_Iterator_](http://en.wikipedia.org/wiki/Iterator_pattern) (I) patterns (hence CVI). A small [_Strategy_](http://en.wikipedia.org/wiki/Strategy_pattern) pattern was thrown in at the end but is largely irrelevant to the discussion. The main focus of this project is to evaluate whether a _Visitor_ or an _Iterator_ is the better way to move through a _Composite_. The primary classes are exercised by unit tests.

### Composite

The _Composite_ is relatively straight-forward. It's a simple structure that borrows the essence from another project representing financial account codes so that it's realistic. It has the usual classes: the _Component_ (`AbstractElement`), the _Composite_ (`CodeAggregator`) and the _Leaf_ (`LineItem`). A set of account codes are generated from a text definition and stored in a _Composite_. A _Visitor_ and an _Iterator_ are used to list the codes in a human-readable format.

I chose to implement the child management functions on the _Composite_. This is a simple way to prevent adding children to a _Leaf_. The _Component_ (rather than the _Composite_) holds the children and has operations such as `isLeaf()`, `isRoot()` and `getParent()`.

### Visitor

The `accept()` method is specified on `AbstractElement` (the _Element_) and defined on `CodeAggregator` and `LineItem` (the two _Concrete Elements_). It has one argument, the `IVisitor` interface, which itself defines two visit methods (one for each concrete element). Overloading is not used on the method name as recommended. A _Concrete Visitor_ (`ConvertToString`) is defined as part of the unit test.

The _Composite_ specifies the order the codes are generated in. The _Visitor_ is unaware of the order and cannot influence it. It simply processes a _Composite_ or a _Leaf_ as they are handed to it.

### Iterator

The _Iterator_ implements the Java [Iterator](http://docs.oracle.com/javase/8/docs/api/java/util/Iterator.html) interface and evolved over time. Initially it replicated the ordering of the _Visitor_ (Depth First, Pre-Order) using a simple recursive algorithm internally. It was then extended to implement a second ordering (Depth First, Post-Order), again internally. The ordering was selected at the time of construction of the _Iterator_ via a parameter.

### Strategy

The _Iterator_ was further modified to use a _Strategy_ to determine the ordering. A new interface (`IElementOrderer`) was created and passed into the _Iterator_'s constructor. The ordering algorithms were externalised into classes (`PreOrderElements` and `PostOrderElements`)
