---
id: wollok.language.object-model.linearization
kind: operation
title: Linearization
parent: wollok.language.object-model
status: shaping
horizon: now
---

Linearization is the operation that turns a declaration's composition into the effective ordered sequence of contributors used by lookup and object construction. A contributor is the declaration itself, a composed Mixin, or a superclass in the transitive composition. Its members remain declared at their source; linearization establishes precedence without copying them into the composing declaration.

## Composition

For a Class, the inputs are the Class declaration, the Mixins it composes in source order, and at most one superclass. If no superclass is declared, the implementation supplies the root Object class. The superclass must be the last direct supertype. A Mixin may compose other Mixins but cannot inherit from a Class. Named objects use the same hierarchy machinery and may compose Mixins and a superclass.

Composition says which declarations contribute. It does not yet say how their members are selected or initialized. A Mixin may itself have a transitive Mixin composition.

## Linearization operation

The result is a stable sequence beginning with the declaration being linearized and proceeding from more specific contributors toward less specific ones. The observed order processes direct Mixins in their written order, expands their inherited contributions, and considers the superclass after the Mixins. The superclass's own hierarchy is expanded in turn.

When two paths reach the same inherited declaration, it appears once. Shared ancestors are placed after the more specific contributors that depend on them. For example, composing M1 and M2 where both inherit M0 yields the observed order M1, M2, M0; reversing the direct composition yields M2, M1, M0. This describes the order evidenced by the implementation and tests, without claiming a C3 or other unverified merge algorithm.

### Contract

| Part | Meaning |
| --- | --- |
| Input | A Class, Mixin, or named object and its resolved direct and transitive Mixin and superclass composition |
| Result | An ordered sequence of effective contributors, beginning with the declaration itself |
| Consumers | Method lookup and super continuation, Field lookup and collection, initialization, abstractness checks, and runtime instantiation |

## Semantic effects

| Consumer | Effect of the sequence |
| --- | --- |
| Method lookup | The first concrete Method with the requested name and arity is selected. The order resolves competing concrete definitions by precedence. |
| super() | Lookup for the executing Method's name and arity continues after the contributor that owns that Method in the receiver's effective sequence. It can therefore continue across Mixin and superclass contributions. |
| Fields | Effective Fields are collected in contributor order. Field lookup selects the first matching Field in that sequence. The sequence is also used when resolving named initialization arguments supplied through the composition. |
| Initialization | The runtime traverses the effective Fields in sequence order to install their default or supplied values, then sends initialize(). In the cited implementation, values can remain lazy; some unnamed objects force Fields after initialize(). Linearization determines traversal order, not when a lazy value is forced. |
| Abstractness | Abstract Methods contributed by the sequence are checked against concrete Methods available through ordered lookup. A matching concrete implementation satisfies the requirement; an unsatisfied requirement leaves the module abstract and prevents instantiation. |

## Invalid compositions and conflicts

- A Class or named object may have at most one superclass, and that superclass must be last in its direct composition.
- A Mixin may inherit only from Mixins.
- A transitive composition cycle is invalid.
- Repeated inherited contributors are collapsed in the result. Repeated inherited Field names are rejected by validation; direct Field name duplication is also rejected.
- Multiple concrete Methods with the same signature are resolved by precedence in the cited implementation; no separate method-ambiguity error is evidenced.
- Repeated names among direct named arguments produce a warning in the cited validator. This is an argument conflict, distinct from contributor ordering.

## Composition, linearization, and reflection

Composition identifies the declarations and members that can contribute. Linearization orders those declarations for semantic operations. Reflection or introspection would let a program query that structure directly; it is separate from both composition and linearization.

The cited Wollok TypeScript runtime has limited reflection evidence: ObjectMirror.instanceVariables traverses allFields and returns mirrors for those fields, so effective Fields can be inspected in their collected order through that implementation. The reviewed sources do not confirm public operations that return a Class's Mixins, superclass, or complete linearization. Direct introspection of those structures remains unconfirmed. Linearization is nevertheless observable through method selection, super(), Field resolution, and initialization effects.

## Evidence status

### Confirmed in the cited implementation and tests

- The hierarchy implementation begins with the declaration, follows Mixins in composition order, processes the superclass after them, and removes repeated inherited declarations.
- The hierarchy test demonstrates a named object's continuation through Mixins and classes, and demonstrates both orders for two Mixins with a common ancestor.
- Method lookup traverses the hierarchy and selects a matching concrete Method; super lookup starts after the current Method's declaring contributor.
- Validation covers inheritance cycles, Mixin-only inheritance, superclass count and position, and duplicate inherited Field names.
- Runtime instantiation uses the ordered Fields and invokes initialize() after installing their values.

### Derived from implementation

The method, Field, abstractness, and initialization effects above follow from consumers of the hierarchy in the cited wollok-ts revision. They are implementation-backed semantic behavior, but the cited material is not a standalone normative language specification. Initialization order describes traversal and assignment setup; lazy evaluation means it does not establish eager evaluation order for Field expressions.

### Open questions

- Whether the observed merge and precedence rules are specified as a stable language guarantee across Wollok implementations.
- Whether method signature collisions are intentionally resolved solely by precedence in every implementation.
- Whether Wollok exposes, or intends to expose, direct queries for Mixins, superclass, or the full linearization. The cited reflection evidence confirms Field inspection only.
- Whether every Wollok runtime uses the same Field setup and initialize() protocol, including which object kinds force lazy Fields after initialization.

## Comparison

The tested super() chain makes linearization a useful description of Wollok's Mixin behavior: treating Mixins only as flattened declarations would omit the continuation point between contributors. This is a narrow comparison with linearization-based mixin systems such as Scala; it does not establish Scala's particular ordering rules for Wollok. Self-style delegation describes lookup between ordinary objects and is not evidence for Wollok's Class and Mixin composition rules.

## Invariants

| Rule | Constraint |
| --- | --- |
| single-superclass | A Class or named object has at most one superclass |
| superclass-last | The superclass is last in direct composition order |
| mixin-parents | A Mixin composes only Mixins |
| acyclic-composition | A declaration cannot occur in its own transitive composition |
| stable-precedence | The same resolved composition yields the same ordered contributors |
| single-contribution | A declaration reached through multiple paths occurs once |
| unique-inherited-fields | Inherited Field names in one effective composition do not conflict |

## Evidence

- [wollok-ts hierarchy, effective members, lookup, and abstractness](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/model.ts#L468-L522)
- [wollok-ts inherited-field initialization checks](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/helpers.ts#L25-L40) and [super lookup](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/helpers.ts#L461-L466)
- [wollok-ts composition and duplicate Field validation](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/validator/index.ts#L134-L212) and [inherited Field name validation](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/validator/index.ts#L257-L284)
- [wollok-ts runtime Field setup and initialize() protocol](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/interpreter/runtimeModel.ts#L794-L830)
- [wollok-ts method dispatch and super execution](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/interpreter/runtimeModel.ts#L700-L710) and [super execution](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/interpreter/runtimeModel.ts#L640-L650)
- [Mixin hierarchy tests, including shared ancestors and super chains](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/mixins/hierarchy.wtest)
- [wollok-ts ObjectMirror Field introspection](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/wre/mirror.ts#L5-L25)