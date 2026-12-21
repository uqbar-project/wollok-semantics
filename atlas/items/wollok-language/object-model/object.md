---
id: wollok.language.object-model.object
kind: entity
title: Object
parent: wollok.language.object-model
status: shaping
horizon: now
---

An Object is a Wollok value that can receive messages. It has an identity and may hold state in
Fields. Its available behavior comes from the declaration that defines it and from that
declaration's inherited hierarchy.

Objects are not limited to instances created from Classes. A named `object` declaration denotes
one Object directly and cannot be used as the target of `new`. Class instantiation, named object
declarations, literals, collections, and Closures all produce values that participate in the
Object protocol.

```mermaid
flowchart LR
  Class["Class"] -->|new creates| Object["Object"]
  NamedDeclaration["Named object declaration"] -->|denotes one| Object
  Object -->|stores state in| Fields["Fields"]
  MessageSend["Message Send"] -->|targets receiver| Object
  Object -->|selects through its hierarchy| Method["Method"]
  Object -->|has stable| Identity["Identity"]
```

## Relations

| Relation | Target | Cardinality | Meaning |
| --- | --- | --- | --- |
| `class` | [[wollok.language.object-model.class\|Class]] | zero or one | Class from which the Object was instantiated; named objects are declared directly |
| `state` | [[wollok.language.object-model.field\|Field]] | zero or many | Per-object bindings that hold its state |
| `behavior` | [[wollok.language.object-model.method\|Method]] | zero or many | Methods available through the defining declaration and its inherited hierarchy |
| `receives` | [[wollok.language.object-model.message-send\|Message Send]] | zero or many | Interactions for which this Object is the receiver |

## Behaviors

| Behavior | Inputs | Result | Meaning |
| --- | --- | --- | --- |
| `initialize` | none | no meaningful value | Lifecycle hook sent after initial Field values have been established |
| `identity` | none | unique identity value | Answers the stable identity of this Object in the running Wollok environment |
| `===` | another Object | Boolean | Compares Object identity |
| `==` | another Object | Boolean | Compares equality; by default delegates to identity and may be overridden |
| `toString` | none | String | Answers the Object's string representation; by default its kind description |
| `messageNotUnderstood` | message name and arguments | exception | Handles a Message Send for which no matching Method exists |
| `error` | message | exception | Raises a domain exception whose source is this Object |

The complementary messages `!==` and `!=` negate identity and equality respectively. `equals` is
an alias for `==`; `shortDescription` and `printString` delegate to `toString` by default.

## Identity And Equality

Every Object has an identity that remains stable during its lifetime. The default equality
protocol compares identities, so two separately created Objects are unequal unless their class
overrides `==` with value semantics. Identity comparison remains available through `===` even when
equality is overridden.

A reference names an Object; it is not the Object itself. Multiple references may therefore reach
the same identity and observe the same mutable state.

## State

An Object owns one binding for every Field contributed by its defining declaration and inherited
hierarchy. Mutable Fields may change after creation. Constant Fields may be initialized but not
subsequently reassigned.

Property does not introduce a second storage mechanism: it exposes Field access through generated
messages.

## Message Reception

A Message Send first evaluates an Object as its receiver. Method selection uses the receiver's
behavior hierarchy and the message name and arity. If no concrete Method matches, the same receiver
is sent `messageNotUnderstood` with the original message name and arguments.

## Evidence

- [`wollok-language` Object protocol](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/src/wollok/lang.wlk#L123-L260)
- [`wollok-language` named Object cannot be instantiated](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/customObjects/namedObjects/objectinstance.wtest#L1-L18)
- [`wollok-ts` runtime Object realization](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/interpreter/runtimeModel.ts#L173-L239)
- [`wollok-ts` message reception and fallback](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/interpreter/runtimeModel.ts#L703-L724)
- [`wollok-ts` Object initialization](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/interpreter/runtimeModel.ts#L793-L829)

