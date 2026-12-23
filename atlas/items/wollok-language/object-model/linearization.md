---
id: wollok.language.object-model.linearization
kind: operation
title: Linearization
parent: wollok.language.object-model
status: shaping
horizon: now
---

Linearization es la operación semántica que transforma la composición declarada de una Class, un Mixin o un named object en una secuencia efectiva de contributors. Cada contributor conserva la identidad y propiedad de sus declaraciones: la operación fija precedencia para resolver comportamiento y estado, sin copiar Methods ni Fields a la declaración que compone.

```mermaid
flowchart LR
  Composition[Class, Mixins y superclass] --> Linearization
  Linearization --> Lookup[Method lookup y super]
  Linearization --> Fields[Fields efectivos]
  Linearization --> Init[Protocolo de inicialización]
  Linearization --> Abstractness[Satisfacción de Methods abstractos]
  Fields --> Reflection[Introspección de variables de instancia]
```

## Composition

Una Class declara sus propios Fields y Methods, cero o más Mixins en orden de composición y, como último elemento directo, a lo sumo una superclass. Si no declara una superclass, la implementación enlaza la Class con Object. Un Mixin aporta sus declaraciones y puede componer otros Mixins, pero no una Class. Los named objects siguen un modelo de composición análogo: pueden aportar Mixins y una superclass.

Las referencias de composición pueden llevar argumentos nombrados para inicializar Fields aportados por esos contributors. La composición determina qué declaraciones participan; por sí sola no selecciona cuál implementación gana ni cuándo se evalúa una expresión de Field.

## Linearization

### Entrada y resultado

La entrada es una declaración y su grafo transitivo de composición: sus Mixins directos, los Mixins de esos Mixins y la superclass con sus propios contributors. La salida es una secuencia ordenada de declaraciones desde la más específica hacia las menos específicas. La propia declaración ocupa la primera posición. El resultado se usa como vista efectiva común; no altera la composición fuente.

La implementación observada expande los Mixins directos en orden de declaración y considera luego la superclass directa. Expande recursivamente cada contributor y colapsa una declaración heredada repetida para que sus miembros aparezcan una sola vez. Cuando varias rutas comparten un ancestro, ese ancestro queda después de las contribuciones más específicas de esas rutas. Por ejemplo, para M1 y M2 que ambos heredan M0, las pruebas observan [M1, M2, M0] al componer M1 and M2, y [M2, M1, M0] al invertirlos. La secuencia también conserva el orden de continuación a través de Mixins y superclasses.

Esta es la precedencia observada en Wollok y en la implementación citada. No se postula una regla C3 ni otra regla importada: el algoritmo de mezcla general, más allá de los casos cubiertos por código y pruebas, queda sujeto a la evidencia disponible.

### Efectos semánticos

| Consumidor | Efecto de la secuencia |
| --- | --- |
| Method lookup | Recorre contributors de más específico a menos específico y devuelve el primer Method concreto que coincide en nombre y aridad. Una implementación de un Mixin puede preceder a otra de un Mixin posterior o de la superclass. |
| `super(args)` | Busca el Method con el mismo nombre y la aridad de los argumentos empezando después del contributor propietario del Method que ejecuta `super`. No salta directamente a la superclass: puede continuar por otro Mixin. Si no existe continuación, el envío falla con MessageNotUnderstood en ejecución. |
| Fields efectivos | `allFields` concatena los Fields de cada contributor en orden de linearización. La búsqueda de un Field por nombre devuelve el primero de esa secuencia. Los Fields heredados con nombres repetidos se reportan como composición inválida; una declaración propia con igual nombre no forma parte de esa comprobación específica. |
| Argumentos y valores iniciales | La creación registra bindings para los Fields en orden de `allFields`. Para cada Field, el valor puede venir de un argumento nombrado de la composición o de su expresión declarada. La búsqueda de argumentos atraviesa la secuencia desde los contributors menos específicos hacia los más específicos, de modo que un argumento más específico prevalece. Argumentos nombrados repetidos se reportan como advertencia. |
| Protocolo de inicialización | Después de registrar los bindings de todos los Fields, la implementación envía `initialize()` a la instancia; la selección de ese Method usa la misma precedencia. Las expresiones de Field se evalúan perezosamente al accederlas, así que el orden de linearización fija el orden de registro y resolución, pero no garantiza que todas las expresiones se fuercen en ese orden. Un `super()` explícito en `initialize()` continúa por el mismo mecanismo; no ejecutar `super()` omite el cuerpo de inicialización heredado. |
| Abstractness | La disponibilidad de implementaciones se calcula sobre la secuencia. La implementación clasifica como abstracta una Class cuando queda un Method abstracto sin implementación concreta accesible; no permite instanciarla. Para named objects también se valida la satisfacción de Methods abstractos heredados en composiciones que heredan definiciones propias. |
| Llamadas a `super` | Además de resolver cada llamada en ejecución, la validación comprueba que Methods que llaman a `super()` tengan una implementación apropiada más adelante en la composición. El orden importa: una implementación ubicada antes del Mixin que llama a `super` no le sirve como continuación. |

### Restricciones y conflictos

| Restricción | Diagnóstico o efecto observado |
| --- | --- |
| Una sola superclass | Una Class o named object no puede declarar más de una superclass. |
| Superclass al final | Si existe una superclass directa, debe ser el último elemento de la composición declarada. |
| Composición acíclica | Una Class o Mixin no puede aparecer en su propia composición transitiva. |
| Herencia de Mixins | Un Mixin sólo puede heredar de otros Mixins. |
| Contributors repetidos | La linearización colapsa contributors transitivos repetidos; una misma declaración aporta sus miembros una sola vez. |
| Fields heredados en conflicto | Nombres de Fields repetidos entre contributors heredados se informan como error de validación. |
| Argumentos de Field repetidos | La repetición de un nombre de argumento dentro de la composición se informa como advertencia; su aceptación no constituye una regla de precedencia establecida. |
| Continuación de `super` ausente | Una llamada puede superar la validación en ciertos contextos, pero si no encuentra un Method siguiente, produce MessageNotUnderstood en ejecución. |
| Methods abstractos sin resolver | Una Class con Methods abstractos pendientes no se puede instanciar; las composiciones de named objects también se validan para requisitos heredados pertinentes. |

La coincidencia de Methods por nombre y aridad permite que varias implementaciones participen intencionalmente en una cadena de `super`; que exista más de una implementación concreta no es por sí mismo un conflicto. La precedencia de la secuencia decide cuál se ejecuta primero.

## Reflection e introspección

La semántica de Linearization es observable por sus efectos en el comportamiento, los Fields y la inicialización, aunque no haya una operación pública para consultar el grafo de composición. La biblioteca `wollok.mirror` confirma `ObjectMirror.resolve`, `instanceVariableFor` e `instanceVariables`, que permiten leer Fields de una instancia. La implementación de `instanceVariables` recorre `allFields` y construye la lista en ese orden; esto hace observable el orden de Fields en esa implementación, pero no confirma que el orden sea un contrato reflexivo estable.

No se encontró evidencia de operaciones reflexivas públicas `mixins`, `superclass` o `linearization`. La existencia y el contrato de una API que exponga directamente esas relaciones u orden siguen sin confirmarse.

## Alcance comparativo

La composición de Wollok no se describe sólo como aplanar Traits sin continuación: las pruebas muestran que `super()` atraviesa implementaciones aportadas por Mixins según la secuencia efectiva, un aspecto que ayuda a distinguirla de la composición aplanable de los Traits originales. La similitud con la linearización de Traits/Mixins de Scala sirve sólo como contraste conceptual; no establece para Wollok el algoritmo ni las restricciones de Scala. Self modela delegación entre objetos ordinarios, no esta composición estática de declaraciones de Class y Mixin.

## Estado de la evidencia

**Confirmado por pruebas de lenguaje:** el orden declarado de Mixins afecta el orden de `super()`; la superclass aparece después de los Mixins; los ancestros comunes se recorren una sola vez; la inicialización por argumentos cubre Fields heredados y de Mixins; `initialize()` puede continuar mediante `super()`; no se permite instanciar una Class que conserva Methods abstractos; la introspección de instancia permite leer variables.

**Inferido de la implementación:** la operación central es `Module.hierarchy`; `allMembers`, `allFields`, `allMethods`, `lookupField`, `lookupMethod`, abstractness y resolución de argumentos derivan de ella. El orden retornado por `ObjectMirror.instanceVariables` sigue `allFields`. Estas observaciones describen las revisiones citadas y no sustituyen por sí solas una garantía normativa independiente.

**Abierto:** si la especificación garantiza el algoritmo completo de mezcla y su estabilidad entre implementaciones; si la lista reflexiva de Fields tiene orden contractual; y si Wollok pretende exponer directamente la composición o su linearización.

## Evidence

- [`wollok-ts` hierarchy, Fields, Methods, lookup y abstractness](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/model.ts#L468-L544)
- [`wollok-ts` continuación de `super` y validación del orden de superclass](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/helpers.ts#L461-L467) · [`validator`](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/validator/index.ts#L134-L212)
- [`wollok-ts` conflictos de Fields, Methods abstractos e implementación de `super`](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/validator/index.ts#L277-L284) · [`validación de llamadas a super`](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/validator/index.ts#L425-L435)
- [`wollok-ts` creación de instancias y registro de Fields](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/interpreter/runtimeModel.ts#L638-L653) · [`initialization`](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/interpreter/runtimeModel.ts#L794-L830)
- [`wollok-language` pruebas de jerarquía y ancestros compartidos](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/mixins/hierarchy.wtest#L1-L41)
- [`wollok-language` patrón stackable y continuación entre Mixins](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/mixins/stackableMixinsPattern.wtest#L1-L38) · [`super sin continuación`](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/mixins/callingSuperThrowsErrorIfNotImplementedInClass.wtest#L1-L16)
- [`wollok-language` argumentos nombrados y Fields en la linearización](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/language/initialization/defaultValuesForLinearizationInClasses.wtest#L1-L61) · [`initialize` y `super()`](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/language/initialization/initializeMethodOnClassesBasic.wtest#L1-L39)
- [`wollok-language` espejo de variables de instancia](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/src/wollok/mirror.wlk#L1-L46) · [`implementación`](https://github.com/uqbar-project/wollok-ts/blob/a17a505a9f6502c4e68fd5f90de04780537fdd44/src/wre/mirror.ts#L1-L27) · [`prueba`](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/sanity/mirror/instanceVariableMirror.wtest#L1-L45)
- [`validación de Fields heredados con el mismo nombre`](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/validations/shouldNotDuplicateVariablesInLinearization.wlk#L1-L23) · [`Methods abstractos y `super``](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/validations/shouldImplementAllMethodsInHierarchy.wlk#L1-L126) · [`instanciación abstracta`](https://github.com/uqbar-project/wollok-language/blob/b23cbf08b38c56f8e1832504012c413eaf0eaec2/test/validations/shouldNotInstantiateAbstractClass.wlk#L1-L17)
