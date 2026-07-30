# Basic EDU syntax

This page describes the canonical parser vocabulary. Release support for each
capability is separate and is recorded in
[FEATURE_STATUS.md](https://github.com/JoseETeixeira/edu/blob/main/docs/FEATURE_STATUS.md).

## Declarations and functions

Types precede names. Function declarations use the return type, the `function`
keyword, then the name. `const` freezes rebinding.

```edu executable id=doc.wiki.basic-syntax
int function twice(int value) {
    return value * 2;
}

void function main() {
    const int answer = twice(21);
    print("EDU syntax example");
}
```

The validation manifest owns this example as
`doc.wiki.basic-syntax`. Its release disposition comes from the comprehensive
validation evidence, not from this page.

## Canonical declaration forms

The parser recognizes nullable types, generic parameters on the declaration
name, structural interfaces, classes, and bodyless native bindings:

```edu pseudocode
type MaybeUser = User?;

interface Readable<T> {
    T value;
    T function read(T fallback);
}

class Box<T = int> implements Readable {
    private T value;
    public T function read(T fallback) {
        return value;
    }
}

export native int function nativeAdd(int left, int right);
```

This block is parser-oriented pseudocode. It is not a claim that every shown
construct is a Supported Construct.

## Modules

Canonical imports are default, named, or namespace imports. Combined and
side-effect-only import forms are rejected.

```edu pseudocode
import User from "users";
import { helper as local } from "helpers";
import * as tools from "tools";

export { local };
export * from "shared";
```

The package resolver interprets package specifiers in project lock context.
Relative module paths remain source-relative.

## Control flow and errors

The parser vocabulary includes `if`/`else`, `while`, `for`, `switch`,
`break`, `continue`, `return`, `try`/`catch`, and `throw`.

```edu pseudocode
while (value < 3) {
    value = value + 1;
}

try {
    throw "problem";
} catch (Error problem) {
    print(problem);
}
```

## Removed competing forms

The canonical grammar rejects:

- leading `template<T>` declarations; generic parameters belong after the
  declaration name;
- plural `exports`;
- explicit `this`;
- native functions with EDU bodies;
- interface methods with bodies;
- multiple class base types;
- combined default-and-named imports;
- side-effect-only imports;
- functions without an explicit return type.

Rejected pre-release syntax has no compatibility mode.
