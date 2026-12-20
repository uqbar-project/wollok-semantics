---
id: wollok.language.object-model.message-send
kind: entity
title: Message Send
parent: wollok.language.object-model
status: shaping
horizon: now
---

A Message Send is an expression that requests named behavior from a receiver Object. It contains a
message name and zero or more argument expressions. Evaluation determines the receiver and argument
values, selects compatible behavior from the receiver's hierarchy, and evaluates that behavior with
the receiver as `self`.

A Message Send denotes the request made by a program; it is distinct from the Method selected to
answer it. The same send may therefore select different Methods for receivers with different
behavior, while an unmatched send enters the receiver's message-not-understood protocol.

