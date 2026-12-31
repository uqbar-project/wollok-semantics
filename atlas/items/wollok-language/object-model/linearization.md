---
id: wollok.language.object-model.linearization
kind: operation
title: Linearization
parent: wollok.language.object-model
status: shaping
horizon: now
---

Linearization is the semantic operation that turns the declared composition of a Class, Mixin, or named object into an effective ordered sequence of contributors. Each contributor retains the identity and ownership of its declarations. Linearization establishes precedence for behavior and state without copying Methods or Fields into the composing declaration.

```mermaid
flowchart LR
  Composition[Class, Mixins, superclass] --> Linearization
  Linearization --> Lookup[Method lookup and super]
  Linearization --> Fields[Effective Fields]
  Linearization --> Init[Instantiation and initialization]
  Linearization --> Abstractness[Abstract Method satisfaction]
  Fields --> Reflection[Instance variable introspection]
```

## Composition

A Class declares its own Fields and Methods, zero or more Mixins in composition order, and at most one superclass as its last direct composition element. When no superclass is declared, the implementation links the Class to Object. A Mixin contributes its declarations and may compose other Mixins, but not a Class. Named objects follow an analogous composition model: they may include Mixins and a superclass.

Composition references may carry named arguments to initialize Fields contributed by those declarations. Composition determines which declarations participate; by itself, it does not determine which implementation wins or when a Field expression is evaluated.

## Linearization

### Input and result

The input is a declaration and its transitive composition graph: its direct Mixins, the Mixins composed by those Mixins, and its superclass with that superclass's contributors. The result is an ordered sequence of declarations from most specific to least specific, with the composing declaration first. Consumers use this sequence as a shared effective view; it does not alter the source composition.

Language tests confirm that declared Mixin order affects the observed hierarchy, that the superclass follows the Mixins, and that a shared ancestor contributes only once. For example, if M1 and M2 both inherit M0, composing M1 and M2 produces the tested order [M1, M2, M0]; reversing the direct Mixins produces [M2, M1, M0]. These examples establish the tested cases, not a general rule that every shared ancestor must follow every more specific contributor in all possible graphs.

In the cited TypeScript implementation, hierarchy construction processes contributors in order. When incorporating a contributor's hierarchy, it removes from the accumulated sequence entries that also occur in that hierarchy, then appends the contributor's hierarchy. This implementation detail accounts for the tested diamond order, but the language tests do not by themselves guarantee this complete merge algorithm for every graph or implementation. No C3 or other imported linearization rule is assumed.

### Semantic consumers and relations

Linearization supplies precedence to [Method](wollok.language.object-model.method) lookup and `super` continuation, orders effective [Fields](wollok.language.object-model.field), and informs [Instantiation](wollok.language.object-model.instantiation). [Class](wollok.language.object-model.class) and [Mixin](wollok.language.object-model.mixin) define the composition inputs. The Method, Field, and Instantiation items describe their respective operations; this item specifies the contributor order they consume.

| Consumer | Effect of the sequence |
| --- | --- |
| Method lookup | Searches contributors from most specific to least specific and selects the first concrete Method matching the name and arity. An implementation from one Mixin can precede an implementation from a later Mixin or the superclass. |
| `super(args)` | Continues the Method with the same name and the arity of the supplied arguments, starting after the contributor that owns the executing Method. It can continue into another Mixin before reaching the superclass. For example, with the order [M1, M2, M0], if M1 calls `super()` and M2 implements the same Method, execution continues in M2; M2 may in turn continue to M0. If there is no next implementation, the send fails at runtime with MessageNotUnderstood. |
| Effective Fields | `allFields` concatenates each contributor's Fields in linearization order. Lookup by Field name selects the first Field in that sequence. Repeated names among inherited Fields are reported as invalid composition; a same-named declaration on the composing type is outside that specific check. |
| Field bindings and defaults | Instantiation registers bindings for Fields in `allFields` order. A Field's value may come from a named composition argument or from its declared expression. Composition argument lookup traverses contributors from least specific to most specific, so a more specific composition argument takes precedence over a less specific one. Explicit named arguments passed to `new` take precedence over composition defaults. Repeated named arguments are reported as a warning. |
| Initialization | Once bindings for all Fields have been registered, the implementation sends `initialize()` to the instance, selecting that Method with the same precedence. Field expressions are evaluated lazily when accessed, so linearization determines binding registration and resolution order but does not guarantee that every expression is forced in that order. An explicit `super()` in `initialize()` continues through the same mechanism; omitting it skips the inherited initialization body. The [Instantiation](wollok.language.object-model.instantiation) item owns the complete creation and initialization protocol, including the precedence of explicit `new` arguments over composition defaults. |
| Abstractness | Implementation availability is calculated over the sequence. The implementation classifies a Class as abstract when an abstract Method remains without an accessible concrete implementation and disallows instantiation. Named objects are also checked for relevant inherited abstract requirements when they inherit their own definitions. |
| Validation of `super` | In addition to resolving each call at runtime, validation checks that Methods calling `super()` have an appropriate implementation later in the composition. Position matters: an implementation earlier than the Mixin that calls `super` cannot serve as its continuation. |

### Constraints and conflicts

| Constraint | Observed diagnostic or effect |
| --- | --- |
| Single superclass | A Class or named object cannot declare more than one superclass. |
| Superclass last | When present, a direct superclass must be the last declared composition element. |
| Acyclic composition | A Class or Mixin cannot occur in its own transitive composition. |
| Mixin inheritance | A Mixin can inherit only from other Mixins. |
| Repeated contributors | The implementation collapses repeated transitive contributors so that a declaration contributes its members once. The diamond tests confirm this for their cases. |
| Conflicting inherited Fields | Repeated Field names among inherited contributors are reported as a validation error. |
| Repeated Field arguments | Repeating an argument name in composition is reported as a warning; acceptance of the repetition does not establish a stable precedence rule. |
| Missing `super` continuation | A call can pass validation in some contexts but produces MessageNotUnderstood at runtime if no next Method is found. |
| Unresolved abstract Methods | A Class with unresolved abstract Methods cannot be instantiated. Named object compositions are also checked for pertinent inherited requirements. |

Multiple concrete Methods with the same name and arity are not inherently a conflict. They can intentionally participate in a `super` chain; the sequence determines which one runs first and which one is next.

## Reflection and introspection

Linearization is observable through its effects on behavior, Fields, and initialization even if no public operation exposes the composition graph. The `wollok.mirror` library provides `ObjectMirror.resolve`, `instanceVariableFor`, and `instanceVariables` to read an instance's Fields. The implementation of `instanceVariables` traverses `allFields` and builds the list in that order. This makes Field order observable in that implementation, but does not establish it as a stable reflective contract.

No evidence was found for public reflective operations named `mixins`, `superclass`, or `linearization`. Whether an API directly exposing those relations or their order exists, and what contract it would have, remain unconfirmed.

## Pending Review

```atlas-assertion
{
  "statement": "At the cited Wollok TS revision, ObjectMirror.instanceVariables() returns mirrors in the order of the target module’s allFields sequence.",
  "question": "Should Wollok guarantee that reflection enumerates instance variables in effective field order, or may implementations choose their own order?",
  "evidence": "https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/wre/mirror.ts#L20-L26"
}
```

## Evidence status

**Confirmed by language tests:** declared Mixin order affects `super()` continuation; the superclass follows Mixins; shared ancestors are visited once in the tested hierarchy cases; named composition arguments initialize inherited and Mixin Fields; `initialize()` can continue through `super()`; a Class with unresolved abstract Methods cannot be instantiated; instance reflection can read variables.

**Inferred from the implementation:** `Module.hierarchy` is the central operation; `allMembers`, `allFields`, `allMethods`, `lookupField`, `lookupMethod`, abstractness, and argument resolution derive from it. The cited TypeScript implementation builds the hierarchy by removing repeated entries from the accumulated sequence before appending the next contributor hierarchy. `ObjectMirror.instanceVariables` follows `allFields`. These observations describe the cited revisions and do not alone establish an independent normative guarantee.

**Open:** whether the language specification guarantees the complete merge algorithm and its stability across implementations; whether reflective Field list order is contractual; and whether Wollok intends to expose composition relations or linearization directly.

## Evidence

- [`wollok-ts` hierarchy, Fields, Methods, lookup, and abstractness](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/model.ts#L468-L544)
- [`wollok-ts` `super` continuation and superclass order validation](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/helpers.ts#L461-L467) · [`validator`](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/validator/index.ts#L134-L212)
- [`wollok-ts` Field conflicts, abstract Methods, and `super` implementation](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/validator/index.ts#L277-L284) · [`validation of `super` calls`](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/validator/index.ts#L425-L435)
- [`wollok-ts` instance creation and Field binding registration](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/interpreter/runtimeModel.ts#L638-L653) · [`initialization`](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/interpreter/runtimeModel.ts#L794-L830)
- [`wollok-language` hierarchy and shared ancestor tests](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/mixins/hierarchy.wtest#L1-L41)
- [`wollok-language` stackable Mixin pattern and continuation between Mixins](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/mixins/stackableMixinsPattern.wtest#L1-L38) · [`super` without a continuation](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/mixins/callingSuperThrowsErrorIfNotImplementedInClass.wtest#L1-L16)
- [`wollok-language` named arguments and Fields in linearization](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/language/initialization/defaultValuesForLinearizationInClasses.wtest#L1-L61) · [`initialize` and `super()`](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/language/initialization/initializeMethodOnClassesBasic.wtest#L1-L39)
- [`wollok-language` instance variable mirror](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/src/wollok/mirror.wlk#L1-L46) · [`implementation`](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/wre/mirror.ts#L1-L27) · [`test`](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/mirror/instanceVariableMirror.wtest#L1-L45)
- [`validation of duplicate inherited Fields`](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/validations/shouldNotDuplicateVariablesInLinearization.wlk#L1-L23) · [`abstract Methods and `super`](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/validations/shouldImplementAllMethodsInHierarchy.wlk#L1-L126) · [`abstract Class instantiation`](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/validations/shouldNotInstantiateAbstractClass.wlk#L1-L17)
