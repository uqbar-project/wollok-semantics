---
id: wollok.language.object-model.class
kind: entity
title: Class
parent: wollok.language.object-model
status: shaping
horizon: now
---

A Class is a named declaration that describes a family of Objects. It contributes Fields and
Methods, may inherit behavior and state, and can be instantiated with `new` when all of its
abstract Methods have concrete implementations.

A Class is not itself the runtime Object produced by instantiation. Each successful `new`
expression creates and initializes a distinct Object governed by the Class.

```mermaid
flowchart LR
  Superclass["Superclass"] -->|contributes inherited members| Class["Class"]
  Mixins["Mixins"] -->|compose members into| Class
  Fields["Fields"] -->|declare state| Class
  Methods["Methods"] -->|declare behavior| Class
  New["new Class(named arguments)"] -->|instantiates| Class
  Class -->|creates| Object["Object"]
  Arguments["Named arguments"] -->|initialize Fields| Object
  Defaults["Field defaults"] -->|initialize remaining Fields| Object
  Object -->|receives initialize| Initialize["initialize Method"]
```

## Relations

| Relation | Target | Cardinality | Meaning |
| --- | --- | --- | --- |
| `superclass` | Class | zero or one | Class whose state and behavior are inherited; every Class except `Object` has `Object` as its explicit or implicit root |
| `mixins` | Mixin | zero or many | Reusable behavior and state composed into the Class hierarchy |
| `fields` | Field | zero or many | State declarations contributed by the Class |
| `methods` | [[wollok.language.object-model.method\|Method]] | zero or many | Behavior declarations contributed by the Class |
| `instances` | [[wollok.language.object-model.object\|Object]] | zero or many | Distinct Objects successfully created from the Class |

## Behaviors

| Behavior | Inputs | Result | Meaning |
| --- | --- | --- | --- |
| `instantiate` | named Field arguments | new Object | Creates an Object, establishes all inherited and local Field bindings, then sends `initialize` |
| `selectMethod` | message name and argument count | Method or no match | Chooses the first matching concrete Method in the Class hierarchy |
| `resolveField` | Field name | Field or no match | Resolves a local or inherited Field declaration |
| `inherits` | another Class or Mixin | Boolean | Answers whether that declaration participates in this Class's hierarchy |

These behaviors describe the semantic role of a Class. They are not messages sent to Class names
by Wollok programs.

## Inheritance

A Class may have at most one superclass. When no superclass is written, the Class implicitly
inherits from `wollok.lang.Object`; `Object` itself has no superclass. Mixins may also participate
in the hierarchy, but a Class superclass must be last in the declared linearization.

Inherited Fields and Methods participate in instances as if they belonged to the complete Class
hierarchy. A local Method with the same name and compatible arity takes precedence over an
inherited Method. `super` continues lookup after the declaration that owns the executing Method.

## Abstractness

A Method declaration without a body is abstract. A Class is abstract while any abstract Method in
its hierarchy lacks a concrete implementation. Abstract Classes cannot be instantiated; a
subclass becomes instantiable by implementing every remaining abstract Method.

## Instantiation

`new` accepts named arguments corresponding to Fields, including inherited Fields. Instantiation
is rejected when its target is not a Class, when the Class is abstract, when an argument names no
Field, or when a required Field has neither an argument, a default expression, nor initialization
through `initialize`.

For each Field, an explicit `new` argument takes precedence over its inherited or declared default.
Default expressions are evaluated in the context of the new Object. After all Field bindings have
been established, the Object receives the zero-argument `initialize` message. This is an
initialization protocol rather than a constructor selected by positional signature.

## Evidence

- [`wollok-language` Class instantiation sanity suite](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/classes/instantiation.wtest)
- [`wollok-language` abstract Class sanity test](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/classes/abstract.wtest)
- [`wollok-ts` Class and hierarchy model](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/model.ts#L425-L572)
- [`wollok-ts` Class instantiation validation](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/interpreter/runtimeModel.ts#L580-L605)
- [`wollok-ts` Object allocation and Field initialization](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/interpreter/runtimeModel.ts#L793-L829)

