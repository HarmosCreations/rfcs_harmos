# Improve Object-Oriented Development in Luau

## Summary

This proposal aims to improve the experience of writing object-oriented code in Luau while remaining fully backwards compatible.

Luau already supports prototype-based object-oriented programming through tables and metatables. 
However, building reusable object libraries still requires considerable boilerplate, manual typing, and custom runtime infrastructure.

This proposal focuses on reducing that boilerplate and improving the developer experience without changing existing syntax or behavior.

---

## Motivation

Many developers use Luau to build reusable libraries, game systems, frameworks, and APIs using prototype-based objects.

While this is fully possible today, several common patterns require manual work that could instead be handled by the language or type checker.

The issues presented below are based on my experience developing reusable object systems for Luau.

---

## Design

This proposal is divided into several independent improvements.

---

## Problem 1 — `self` has no user-defined type

### Current behavior

When writing methods, `self` is not automatically associated with the exported object type.

I often write:

```luau
export type Account = typeof(Account.new("", 0))

function Account:Deposit(amount)
    local self = self :: Account

    self.balance += amount
end
```

This cast must be repeated inside every method.
Additionally, if object fields are initialized outside the constructor, `typeof(Account.new())` may no longer accurately describe the final object.

### Proposed solution

Allow developers to explicitly declare the type of `self`.

Example:

```luau
export type self = typeof(Account.new("", 0))
```

Once defined, every method using colon syntax would automatically infer

```luau
self : self
```

without requiring a manual cast.

The declaration should also be exportable so other modules can reuse the same object type.

### Benefits

* Eliminates repetitive casts.
* Improves autocomplete.
* Improves type checking.
* Reduces boilerplate.

---

## Problem 2 — No language support for encapsulation

### Current behavior

Luau has no built-in concept of:
* private fields
* protected fields
* read-only fields

How i went around this:

developer discipline

This rely on developer discipline and cannot be enforced by the type checker.

or

```luau
self.ThisIsPublic = nil -- everyone can read & write.
self.THIS_IS_READONLY = nil -- everyone can read.
self._ThisIsPrivate = nil -- only env can read & write.
self._THIS_IS_PRIVATE_READONLY = nil -- only env can read.
self.this_is_protected = nil -- everyone can read, but only the env can write.
```

Implemented my own access fields recognized by their name using full customization of `__index` & `__newindex`
Implementing a enforcement like that introduces additional complexity and overhead.

### Proposed solution

Introduce optional access modifiers.

Example syntax:

```luau
public Value: number

private InternalState: number

protected Health: number

const public Name: string

const private Id: number
```

The exact syntax is flexible.

The important goal is allowing both the compiler and type checker to enforce visibility and read-only rules.

### Benefits

* Less boilerplate.
* Better API safety.
* Easier library development.
* Eliminates many custom metatable implementations.

---

## Drawbacks

Each proposed improvement requires additional compiler and type-checker work.
Introducing access modifiers would also require careful design to avoid unnecessary complexity.

---

## Alternatives

Developers can already implement all of these features manually using:

* metatables
* userdata
* naming conventions
* custom object frameworks

However, these implementations vary between libraries, increase boilerplate, and cannot always be verified by the type checker.

another intresting article click [here](https://github.com/luau-lang/rfcs/pull/216) or [here](https://github.com/InfraredGodYT/rfcs/blob/patch-1/docs/syntax-classes.md)
