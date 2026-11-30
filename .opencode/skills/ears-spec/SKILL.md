---
name: ears-spec
description: Formal EARS (Easy Approach to Requirements Syntax) authoring rules, banned ambiguity blacklist, deterministic test mapping, and Zero-Assumption clarification protocol.
---

# Skill: Formal EARS Specification & Clarification (`ears-spec`)

Use this skill whenever authoring, patching, or auditing `sdd/specs/SPEC-XXX-slug/spec.md` and `clarify.md`.

## 1. Six Mandatory EARS Patterns

100% of functional requirements (`RF-xxx`) MUST conform to one of these exact patterns:

1. **Ubiquitous:** `The <system> SHALL <observable response>.`
2. **Event-Driven:** `WHEN <trigger/event>, the <system> SHALL <observable response>.`
3. **State-Driven:** `WHILE <state/precondition>, the <system> SHALL <observable response>.`
4. **Optional Feature:** `WHERE <feature/configuration enabled>, the <system> SHALL <observable response>.`
5. **Unwanted Behavior / Exception:** `IF <anomalous condition/failure>, THEN the <system> SHALL <observable response>.`
6. **Complex:** `WHILE <state>, WHEN <event>, [IF <exception>, THEN] the <system> SHALL <observable response>.`

## 2. Deterministic Mapping to Unit Tests

- `WHILE` -> **Arrange / Given** (initial state or fixture)
- `WHEN` / `IF` -> **Act / When** (stimulus or fault injection)
- `SHALL` -> **Assert / Then** (observable, verifiable outcome)

## 3. Banned Ambiguous Terms (Zero Tolerance)

Reject any requirement or acceptance criterion containing unquantified vague terms:
`TODO`, `TBD`, `to be defined`, `appropriate`, `adequate`, `reasonable`, `optimal`, `fast`, `efficient`, `when possible`, `as needed`, `etc.`, `and/or`.

Every limit, threshold, unit, and failure response MUST be explicitly quantifiable.

## 4. Technical Purification Filter (WHAT Only)

Strip all implementation details out of `spec.md` and defer them to `plan.md`:

- No file paths, module names, classes, methods, or signatures.
- No third-party library names, database DDL, JSON internals, or CLI flags.

## 5. Zero-Assumption Clarification Protocol (`clarify.md`)

1. Verify every `WHEN` happy path has matching `IF ... THEN` failure/edge-case coverage (`CB-xxx`).
2. Check empty, null, boundary, duplicate, and out-of-range inputs.
3. Log every finding as `AMB-NNN` with an objective question for the Project Owner.
4. Apply confirmed answers as traceable patches directly to `spec.md`, keeping `CA-xxx` `Covers: RF-xxx, CB-xxx` 100% synchronized before requesting **Gate G1**.
