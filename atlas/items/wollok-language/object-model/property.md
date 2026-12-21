---
id: wollok.language.object-model.property
kind: entity
title: Property
parent: wollok.language.object-model
status: shaping
horizon: now
---

A Property is a [[wollok.language.object-model.field|Field]] whose value is exposed through object messages. Reading a Property sends its
generated accessor message rather than introducing a separate storage mechanism. A mutable
Property also exposes a generated mutation message; a constant Property exposes only reading after
initialization.

Property arguments during instantiation initialize the underlying Field binding. Subsequent access
participates in ordinary message sending and may therefore be overridden as behavior.

