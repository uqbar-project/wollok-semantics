---
id: wollok.language.object-model.field
kind: entity
title: Field
parent: wollok.language.object-model
status: shaping
horizon: now
---

A Field is a declaration of per-Object state. Each Object governed by the declaring Class, Mixin,
or named object has a distinct binding for every effective Field contributed by its complete
composition hierarchy.

Absence of an initialization expression is not the value `null`. It declares that another source
must establish the binding during [[wollok.language.object-model.instantiation|Instantiation]].

## Relations

| Relation | Target | Cardinality | Meaning |
| --- | --- | --- | --- |
| `declaredBy` | Class, Mixin, or named Object | one | Declaration that contributes the Field |
| `defaultExpression` | Expression | zero or one | Expression used when no more specific initialization value is supplied |
| `dependsOn` | Field | zero or many | Inferred dependency when initialization reads another Field; it need not be stored as declared metadata |

## States

```mermaid
stateDiagram-v2
  [*] --> Unestablished
  Unestablished --> Established: initialization source yields a value
  Established --> Established: assign, when mutable
```

`Unestablished` is an initialization state, not a Wollok value. In particular, establishing a Field
with `null` moves it to `Established`.

## Behaviors

| Behavior | Inputs | Result | Meaning |
| --- | --- | --- | --- |
| `establish` | initialization value | established binding | Supplies the Field's initial value exactly once for an Object |
| `read` | Object | current value | Observes the value held by that Object's binding |
| `assign` | Object and new value | updated binding | Replaces the value when the Field is mutable |

## Invariants

| Rule | Constraint |
| --- | --- |
| `per-object-binding` | Each Object has its own binding for every effective Field in its composition hierarchy |
| `established-before-publication` | Every effective Field is Established before Instantiation exposes the Object as its result |
| `always-established-after-instantiation` | No operation may return an established Field to the Unestablished state |
| `constant-after-establishment` | A constant Field cannot be assigned after its initial value has been established |
| `dependency-resolution` | Reading another Field during initialization must resolve to a value without recursively forcing an unresolved binding |

## Initialization Metadata

A Field contributes metadata to the input contract of Instantiation. Its name identifies the named
argument that may initialize it. Its default expression, mutability, composition position, and
whether another initialization source is required determine how the binding must be established.

Property adds generated access behavior to a Field; it does not create another state binding.

## Evidence

- [`wollok-language` required and explicitly initialized Fields](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/classes/instantiation.wtest)
- [`wollok-language` dependent Field initialization](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/classes/methodsInitialization.wtest)
- [`wollok-ts` Field model](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/model.ts#L646-L657)
- [`wollok-ts` constant reassignment validation](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/validator/index.ts#L124-L130)
