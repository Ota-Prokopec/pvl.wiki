<!-- The source of the GitHub wiki: .github/workflows/wiki.yml publishes this folder on every push to main, replacing the wiki with it. Edit a page here, through a PR, never in the wiki itself (docs/agents/wiki.md). -->

# PVL wiki

**PVL** (Precompiled Validation Library) validates values against schemas you describe in TypeScript. A schema works in two ways:

*   **Interpreted**: `@pcvl/schema` walks the schema at runtime. Each schema object runs its own steps in order and calls the schemas nested in it.
*   **Compiled**: `@pcvl/compiler` reads the schema from your source ahead of time and writes plain `if`/`for` code that does the same checks, with nothing left to walk at runtime.

Both ways accept and reject the same values, report the same Issues, and type the same. These pages show, with a graph for each, how every schema works in both.

```mermaid
flowchart LR
    S["pvl.string().min(3)"] --> I["Interpreted: a schema object<br/>runs its steps at runtime"]
    S --> C["pvl compile: the compiler<br/>writes the checks out as code"]
    I --> R["Result: { value } or { issues }"]
    C --> R
```

Start with [Concepts](./Concepts) if a term is new to you.

## How validation works

| Page                                                    | What it shows                                                                      |
| ------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| [Interpreted pipeline](./Interpreted-Pipeline)       | How every interpreted schema runs its Modifiers around its type check              |
| [Compiler build pipeline](./Compiler-Build-Pipeline) | What `pvl compile` does, from the config file to the written Destination Directory |
| [Compiled schema runtime](./Compiled-Schema-Runtime) | The shape every Compiled Schema shares, and how its emitted `_validate` runs       |

## Shared Modifiers

Every schema has these six. Each page shows the Modifier interpreted and compiled.

*   [Optional](./Optional): `.optional()` accepts `undefined`
*   [Nullable](./Nullable): `.nullable()` accepts `null`
*   [Default](./Default): `.default()` replaces `undefined` with a value it then validates
*   [Coerce](./Coerce): `.coerce()` converts the input before the type check
*   [Refine](./Refine): `.refine()` adds your own check
*   [Transform](./Transform): `.transform()` turns the accepted value into another one

## Schemas

| Schema                           | Accepts                                    | Compiles? |
| -------------------------------- | ------------------------------------------ | --------- |
| [String](./String-Schema)     | a `string`                                 | yes       |
| [Number](./Number-Schema)     | a `number` that isn't `NaN`                | yes       |
| [BigInt](./BigInt-Schema)     | a `bigint`                                 | yes       |
| [Boolean](./Boolean-Schema)   | `true` or `false`                          | yes       |
| [Symbol](./Symbol-Schema)     | a `symbol`                                 | yes       |
| [Date](./Date-Schema)         | a valid `Date`, from any realm             | yes       |
| [Function](./Function-Schema) | any callable                               | yes       |
| [Regexp](./Regexp-Schema)     | a `RegExp`, from any realm                 | yes       |
| [Instance](./Instance-Schema) | an `instanceof` a given class              | yes       |
| [Never](./Never-Schema)       | nothing, `undefined`/`null` by Modifier    | yes       |
| [Any](./Any-Schema)           | every value, typed `unknown`               | yes       |
| [Literal](./Literal-Schema)   | exactly one value                          | yes       |
| [Enum](./Enum-Schema)         | one of a set of strings and numbers        | yes       |
| [Object](./Object-Schema)     | an object whose fields match their schemas | yes       |
| [Array](./Array-Schema)       | an array whose elements match one schema   | yes       |
| [Set](./Set-Schema)           | a `Set` whose items match one schema       | yes       |
| [Map](./Map-Schema)           | a `Map` whose keys and values match theirs | yes       |
| [Union](./Union-Schema)       | a value one of several schemas accepts     | not yet   |
