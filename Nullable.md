# Nullable

`.nullable()` makes a [Schema](./Concepts#schema) accept `null` as well. It is a [Shared Modifier](./Concepts#shared-modifier-and-local-modifier), so every Schema has it.

```ts
const deletedAt = pvl.string().nullable();

deletedAt.validate('2026-01-01'); // { value: '2026-01-01' }
deletedAt.validate(null); // { value: null }
deletedAt.validate(undefined); // { issues: [{ code: 'INVALID_TYPE', message: 'Expected string' }] }
```

Unlike [`.optional()`](./Optional), an object key stays required: `null` must be passed explicitly. Chain both to accept either.

## The short version

`null` is accepted on the spot and skips every check after it. Any other value goes on to be checked as usual.

```mermaid
flowchart LR
    V["value"] --> Q{"value === null?"}
    Q -- yes --> OK["accepted as it is"]
    Q -- no --> REST["the type check and every other step"]
```

## Interpreted

`.nullable()` works exactly as `.optional()` does, testing for `null`: it appends a [pre-modifier](./Concepts#pre-modifier-and-post-modifier) tagged `SHORT_CIRCUIT`, whose `{ value: null }` skips the rest of the pre-modifiers, the [type check](./Concepts#type-check) and every post-modifier except a `.transform()`.

```mermaid
flowchart TD
    CALL[".nullable()"] --> ADD["_withPreModifier({ tags: [SHORT_CIRCUIT], fn })"]
    ADD --> RUN["_runPreModifiers reaches it, in chain order"]
    RUN --> FN{"fn(value): value === null?"}
    FN -- "no → null" --> NEXT["the next pre-modifier,<br/>then _checkType, then post-modifiers"]
    FN -- "yes → { value: null }" --> SC["SHORT_CIRCUIT: stop the pre-modifiers,<br/>skip _checkType"]
    SC --> POST["_runPostModifiers skips every step<br/>but a RUNS_AFTER_SHORT_CIRCUIT one (.transform())"]
    POST --> RES["{ value: null }"]
```

## Compiled

`ChainableSchemaEmitter.shortCircuitConditions.nullable` writes the condition `value === null`, and the [Frame](./Concepts#frame) wraps every later check in `if (!(…))`.

```mermaid
flowchart TD
    CALL[".nullable() in schema.preModifierCalls"] --> TAB["_emitPreModifierSteps finds 'nullable'<br/>in shortCircuitConditions"]
    TAB --> COND["condition text: value === null"]
    COND --> GROUP["Frame.groupPreModifierSteps<br/>joins it with any .optional() next to it"]
    GROUP --> WRAP["Frame.composeChecks:<br/>if (!((value === null))) { every later check }"]
```

`pvl.compile(pvl.string().nullable())` compiles to:

<!-- prettier-ignore -->

```ts
_validate(value: unknown, path: ReadonlyArray<PropertyKey>): PvlResult<unknown> {
  const issues: PvlIssue[] = [];
  if (!((value === null))) {
    if (typeof value !== "string") {
      issues.push({ code: "INVALID_TYPE", message: "Expected string", path: path.length > 0 ? path : undefined });
    }
  }
  return issues.length > 0 ? { issues } : { value };
}
```

`pvl.string().nullable().optional()` shares one guard: `if (!((value === null) || (value === undefined)))`.

## Order matters against `.coerce()`

`pvl.string().nullable().coerce()` keeps `null`, while `pvl.string().coerce().nullable()` turns it into `'null'` first. See [Coerce](./Coerce#order-matters-against-optional-and-nullable).

## Source

*   [`chainableInterpretedSchema.ts`](https://github.com/Ota-Prokopec/pvl/blob/main/packages/schema/src/schemas/chainableInterpretedSchema.ts): `nullable()`
*   [`emitters/chainableSchemaEmitter.ts`](https://github.com/Ota-Prokopec/pvl/blob/main/packages/schema-compiler/src/emitters/chainableSchemaEmitter.ts): `nullable`, in `shortCircuitConditions`
*   [`emitters/frame.ts`](https://github.com/Ota-Prokopec/pvl/blob/main/packages/schema-compiler/src/emitters/frame.ts): `groupPreModifierSteps`, `composeChecks`

Further reading: [pipeline.md](https://github.com/Ota-Prokopec/pvl/blob/main/docs/specification/schema/pipeline.md), [ADR-0010](https://github.com/Ota-Prokopec/pvl/blob/main/docs/adr/0010-modifiers-run-in-chain-order-around-the-type-check.md).
