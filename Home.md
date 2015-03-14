# The Design Patterns Project

## Overview

This project is a discussion about _Design Patterns_ based around examples implemented in [Java](https://java.com). It aims to examine the characteristics of key patterns and the trade-offs involved in their use.

## CVI

The package `patterns.cvi` contains a small project to investigate the _Composite_ (C), _Visitor_ (V) and _Iterator_ (I) patterns. A small _Strategy_ pattern was thrown in at the end but is largely irrelevant to the discussion.

### Composite

The _Composite_ is relatively straight-forward. It's a simple structure that borrows the essence from another project representing financial account codes so that it's realistic. It has the usual classes: the _Component_ (`AbstractElement`), the _Composite_ (`CodeAggregator`) and the _Leaf_ (`LineItem`).

I chose to implement the child management functions on the Composite. This seems a simple way to keep from adding children to a leaf. The Component (rather than the Composite) hosts the children and has operations such as `isLeaf()`, `isRoot()` and `getParent()`.
