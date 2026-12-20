# Wollok Semantics

This repository contains a partial, evolving, evidence-backed reconstruction of Wollok's language
semantics. It is open for review by language maintainers, implementors, teachers, and users; it is
not yet a complete or final language specification.

It uses Atlas Markdown conventions so the model can be inspected together with its relationships,
plans, and evidence. The repository distinguishes the theory of Wollok from its realizations:
`wollok-language`, `wollok-ts`, and other implementations are evidence sources, not interchangeable
semantic authorities.

The current model begins with the Object Model and develops Object, Class, and Closure in greater
depth. Claims and evidence stay inside the Entity they describe; they do not become one file or
Atlas Item per assertion. Items with `status: shaping` are reviewable semantic proposals rather
than accepted language authority.

## Review and feedback

The repository is intentionally public so the reconstructed model can be explored in Atlas and
reviewed against Wollok programs, tests, libraries, and implementations. Feedback may confirm a
claim, refine it, identify a missing distinction, or reject it as an implementation detail rather
than language semantics.

Open a GitHub issue with the affected Entity, the proposed change, and supporting evidence. When
possible, link to a stable source revision or provide a minimal Wollok example that distinguishes
the expected behavior.

## Repository structure

Atlas reads the semantic model from `atlas/items`. Collections organize the language theory;
Entities describe language concepts, their relations, behaviors, and evidence. Repository
organization is not intended to mirror an interpreter architecture.

## Initial evidence revisions

- `wollok-language`: `b23cbf08b38c56f8e1832504012c413eaf0eaec2`
- `wollok-ts`: `a17a505a9f6502c4e68fd5f90de04780537fdd44`

Later revisions and other implementations may contribute evidence without silently replacing these
pinned observations.

