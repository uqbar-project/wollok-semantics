---
id: wollok.language.object-model.parameter
kind: entity
title: Parameter
parent: wollok.language.object-model
status: shaping
horizon: now
---

A Parameter is a local name declared by a Method or Closure for a value supplied when that behavior
is applied. Each application creates a binding between the Parameter and its corresponding argument
value for the duration of that evaluation.

Parameters are ordered. A final vararg Parameter may collect the remaining argument values when the
behavior accepts variable arity.

