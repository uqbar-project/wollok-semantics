---
id: wollok.language.object-model.linearization
kind: operation
title: Linearization
parent: wollok.language.object-model
status: shaping
horizon: now
---

Linearization derives one ordered sequence of behavior and state contributions from a Class,
Mixin, or named object's composition hierarchy. The result makes inheritance and Mixin composition
operational: it determines precedence without copying contributed declarations into the composing
declaration.

```mermaid
flowchart LR
  Composition["Class, Mixins, and superclass graph"] --> Linearization
  Linearization --> Contributions["Ordered contributions"]
  Contributions --> Fields["Effective Field order"]
  Contributions --> Methods["Method lookup precedence"]
  Contributions --> Super["Continuation point for super()"]
```

## Contract

| Part | Meaning |
| --- | --- |
| Input | One declaration and its transitive Mixin and superclass contributions |
| Result | An ordered sequence from the most specific contribution toward less specific contributions |
| Consumers | Field collection, Method selection, abstractness, Instantiation, and `super()` |

## Composition Rules

A Class has at most one superclass and may compose multiple Mixins. The superclass is the final
declared element of the direct composition. Mixins may themselves compose other Mixins.

The observed Wollok ordering begins with the declaration itself, continues through its Mixin
contributions in composition order, and reaches its superclass contribution after the Mixins.
Transitive contributions are expanded while repeated inherited contributions are collapsed so one
declaration does not contribute the same member set more than once.

## Semantic Effects

| Consumer | Effect of the ordered result |
| --- | --- |
| Method selection | The first concrete Method matching name and arity is selected |
| `super()` | Lookup continues after the contribution that owns the executing Method |
| Effective Fields | Fields are collected from every contribution in linearized order |
| Instantiation | Field bindings and their initialization sources cover the complete ordered composition |
| Abstractness | Abstract Methods are checked against concrete implementations available through the sequence |

Linearization chooses declaration precedence. It does not by itself decide when a lazy Field
expression is forced or whether a runtime dependency between Field values terminates.

## Pending Review

```atlas-assertion
{
  "statement": "At the cited Wollok TS revision, ObjectMirror.instanceVariables() returns mirrors in the order of the target module’s allFields sequence.",
  "question": "Should Wollok guarantee that reflection enumerates instance variables in effective field order, or may implementations choose their own order?",
  "evidence": "https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/wre/mirror.ts#L20-L26"
}
```

## Invariants

| Rule | Constraint |
| --- | --- |
| `single-superclass` | A Class has at most one superclass |
| `superclass-last` | The superclass is last in the declaration's direct composition order |
| `acyclic-composition` | A declaration cannot contribute to its own transitive composition |
| `stable-precedence` | The same composition produces the same ordered contributions |
| `single-contribution` | A transitive declaration contributes its members at most once to the result |

## Evidence

- [`wollok-ts` hierarchy linearization](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/model.ts#L468-L500)
- [`wollok-ts` Method lookup over the hierarchy](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/model.ts#L504-L520)
- [`wollok-ts` hierarchy validation](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/validator/index.ts#L150-L210)
- [`wollok-language` Mixin hierarchy behavior](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/mixins/hierarchy.wtest)
