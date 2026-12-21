---
id: wollok.language.object-model.instantiation
kind: operation
title: Instantiation
parent: wollok.language.object-model
status: shaping
horizon: now
---

Instantiation creates a new [[wollok.language.object-model.object|Object]] governed by a concrete
[[wollok.language.object-model.class|Class]]. It derives its accepted named inputs from the Class's
effective [[wollok.language.object-model.field|Fields]], establishes every Field binding, executes
the initialization protocol, and exposes the Object only after those obligations succeed.

`new ClassName(...)` requests Instantiation. The expression is the language syntax that invokes the
Operation; it is not the Operation itself.

```mermaid
flowchart TD
  New["new ClassName(named arguments)"] --> Derive["Derive input contract from effective Fields"]
  Derive --> Validate["Validate target, inputs, and initialization coverage"]
  Validate --> Evaluate["Evaluate supplied argument expressions"]
  Evaluate --> Allocate["Allocate a fresh Object identity"]
  Allocate --> Establish["Establish Field bindings in composition order"]
  Establish --> Initialize["Invoke initialize() on the new Object"]
  Initialize --> Verify["Preserve Field and Class invariants"]
  Verify --> Publish["Return the initialized Object"]
```

## Contract

| Part | Meaning |
| --- | --- |
| Receiver | A concrete Class |
| Derived input | Zero or one named initialization value for each effective Field exposed by the Class composition |
| Result | A fresh Object governed by the Class |
| Failure | No Object result is exposed when validation, Field establishment, or initialization fails |

## Derived Input Surface

Instantiation does not declare an independent, positional parameter list. Its accepted input surface
is projected from the effective Fields contributed by the Class, its Mixins, and its superclass
hierarchy.

Each supplied named argument identifies a Field by name. The language binds the resulting value to
that Field automatically; user code does not perform the assignment. A supplied name that identifies
no effective Field is invalid. Supplying `null` is still an explicit initialization value.

For each effective Field, its initial value is resolved from the most specific applicable source:

1. an explicit named argument supplied by the `new` expression;
2. an initialization argument contributed through composition or inheritance;
3. the Field's declared default expression;
4. establishment performed by the initialization protocol.

At least one valid source must cover every required Field.

## Composition And Order

The initialization domain is the Class's complete
[[wollok.language.object-model.linearization|Linearization]], not only its locally declared Fields.
It includes Fields contributed by Mixins and superclasses.

The order must respect both:

- the language's Linearization of Class, Mixin, and superclass contributions;
- the availability required when one Field initialization reads another Field.

A Field initialization expression can observe the new Object as `self`, so declaration order and
evaluation availability are semantically observable. However, linearized collection order is not
necessarily eager evaluation order: an implementation may register a Field's initialization as a
lazy computation and force it when the binding is read.

## Field Dependencies

A `dependsOn` relation can be inferred when a Field initialization reads another Field. Wollok does
not require implementations to construct an explicit dependency graph before Instantiation, and a
cycle in the wider object graph is not invalid by itself. Global Objects and global instances may
refer to one another through lazy bindings.

Initialization fails when resolving a demanded value recursively forces the same unresolved Field
without reaching an Established value. A linter may approximate this rule by building a dependency
graph, distinguishing safe lazy cycles from cycles that must be forced during initialization.

## Initialization Protocol

After Field establishment, Instantiation sends `initialize()` to the new Object. Method selection
uses the Object's effective behavior. An overriding `initialize` continues the inherited
implementation only when it invokes `super()`.

The initialization protocol may refine values and enforce Class invariants, but it must leave every
Field Established. The Object becomes the result of Instantiation only after the protocol completes
successfully.

## Invariants

| Rule | Constraint |
| --- | --- |
| `fresh-identity` | Every successful Instantiation produces a new Object identity |
| `derived-input-only` | Every supplied named input corresponds to an effective Field |
| `complete-coverage` | Every required effective Field has an initialization source |
| `single-binding` | Exactly one binding is created for each effective Field of the new Object |
| `dependency-resolution` | Forcing a Field initialization must resolve every demanded Field without recursively forcing an unresolved binding |
| `composition-complete` | Field establishment covers local, Mixin-contributed, and inherited Fields |
| `initialized-result` | The returned Object satisfies the post-initialization invariants of all its Fields |

## Failures

Instantiation fails when the target is not a Class, the Class is abstract, an input name does not
identify an effective Field, a required Field lacks an initialization source, a Field expression
fails, or `initialize()` fails.

## Evidence

- [`wollok-language` Class instantiation sanity suite](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/classes/instantiation.wtest)
- [`wollok-language` dependent Field order](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/classes/methodsInitialization.wtest)
- [`wollok-language` lazy and cyclic initialization evidence](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/lazy/lazyInitialize.wtest)
- [`wollok-language` permitted and rejected cyclic references](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/lazy/cyclicReferences.wtest)
- [`wollok-ts` hierarchy linearization and effective Fields](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/model.ts#L468-L540)
- [`wollok-ts` Instantiation execution](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/interpreter/runtimeModel.ts#L580-L605)
- [`wollok-ts` Field establishment and initialize invocation](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/interpreter/runtimeModel.ts#L793-L829)
