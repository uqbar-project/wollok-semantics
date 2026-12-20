---
id: wollok.language.object-model.method
kind: entity
title: Method
parent: wollok.language.object-model
status: shaping
horizon: now
---

A Method is a named behavior declaration contributed by a Class, Mixin, or named Object. It may
declare Parameters and a body. When selected for a Message Send, its Parameters bind the supplied
arguments, `self` refers to the receiving Object, and its body determines the result or effect.

Methods participate in inheritance and overriding. A declaration without a body is abstract and
must be implemented before the defining Class hierarchy can be instantiated.

