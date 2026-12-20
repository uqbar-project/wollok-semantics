---
id: wollok.language.object-model.closure
kind: entity
title: Closure
parent: wollok.language.object-model
status: shaping
horizon: now
---

A Closure is an executable Wollok value. It contains a body and may declare Parameters. A Closure
can be assigned to a reference, passed as an argument, returned as a result, stored in a collection,
and evaluated repeatedly.

```mermaid
flowchart LR
  Creation["Lexical creation context"] -->|provides captured references| Closure["Closure"]
  Method["Surrounding Method"] -->|provides self and super context| Closure
  Parameters["Declared Parameters"] -->|bind application arguments| Closure
  Apply["apply Message Send"] -->|evaluates| Closure
  Closure -->|evaluates its body to| Result["Result value"]
```

## Relations

| Relation | Target | Cardinality | Meaning |
| --- | --- | --- | --- |
| `parameters` | [[wollok.language.object-model.parameter\|Parameter]] | zero or many | Parameters bound to the arguments of each application |
| `lexicalReferences` | Reference | zero or many | References retained from the context in which the Closure was created |
| `surroundingMethod` | [[wollok.language.object-model.method\|Method]] | zero or one | Method context that determines `self` and `super` inside the Closure |

## Behaviors

| Behavior | Inputs | Result | Meaning |
| --- | --- | --- | --- |
| `apply` | Arguments matching the declared Parameters | Value produced by the body | Binds the arguments and evaluates the body in the retained lexical and receiver context |
| `toString` | none | String | Returns the source expression from which the Closure was created |

These are the behaviors declared specifically by Closure. As an object, a Closure also responds to
behaviors inherited from Object; those belong to Object semantics rather than being repeated here.

## Application

A Closure is evaluated by sending it the `apply` message. Arguments supplied to `apply` bind to the
Closure's declared [[wollok.language.object-model.parameter|Parameters]] for that application.

A Closure may declare no Parameters, one or more fixed Parameters, or a final vararg Parameter. The
vararg Parameter receives the remaining arguments. Applying a fixed-arity Closure with too many or
too few arguments raises an exception.

## Lexical Context

A Closure retains access to references from the context in which it was created. This access is not
a snapshot of each referenced value: mutation of an outer variable after Closure creation is
observable when the Closure is later applied.

Nested Closures retain this surrounding context across successive applications. A Closure returned
from another Closure can continue using Parameters and references introduced by the outer
application.

## Receiver Context

Within a Closure created while evaluating a [[wollok.language.object-model.method|Method]], `self`
refers to the receiver of that surrounding Method rather than to the Closure value. Nested Closures
preserve the same receiver. A `super` invocation inside a Closure uses the surrounding Method
context.

## Result

When a Closure body ends in an expression, the value of that expression is the result of applying
the Closure. Observed results include ordinary objects, `null`, and other Closures.

## String Representation

The `toString()` representation of a Closure created from source is its source expression, including
its braces, Parameters, and body.

## Evidence

- [`wollok-language` Closure declaration](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/src/wollok/lang.wlk#L3115-L3138)
- [`wollok-language` Closure sanity suite](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/basics/closures/closures.wtest)
- [`wollok-language` super-in-Closure sanity test](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/language/superInvocation.wtest#L24-L46)
- [`wollok-ts` Closure parser](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/parser.ts#L622-L639)
- [`wollok-ts` Closure realization](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/model.ts#L915-L937)
- [`wollok-ts` lexical Context realization](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/interpreter/runtimeModel.ts#L74-L182)
- [`wollok-ts` native Closure application](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/wre/lang.ts#L756-L775)
