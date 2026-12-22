---
paths:
  - "**/*.rs"
trigger: glob
globs: "**/*.rs"
description: "Rust coding rules for writing and reviewing Rust code."
---

<!--
rust.md: Rust rules from the global agent instructions, loaded only when the
agent works on Rust files; agents/README.md documents the mechanism. Claude
Code reads only `paths`; Antigravity reads `trigger`, `globs`, and
`description` and silently drops the rule if `trigger` is missing or invalid.
Quote every glob that starts with `*`. Keep the frontmatter free of comments.
-->

# Rust

* Follow the [Rust Style Guide](https://doc.rust-lang.org/style-guide/).
* Write an absent value as `None`, a null raw pointer as `std::ptr::null()`
  or `std::ptr::null_mut()`, and test a raw pointer with `.is_null()`.
* Give every item the most restrictive visibility its uses allow: none,
  `pub(super)`, `pub(crate)`, then `pub`. Write a private item without a
  modifier, because Clippy's default `needless_pub_self` lint warns on
  `pub(self)`.
* Group related values in a struct with named fields, not a tuple, in every
  return type, parameter, field, and collection element you define. Unpack a
  tuple that a library returns as soon as you receive it:
  `for (key, value) in &map`.
* Define constants that are alternatives of one set, such as states, modes,
  kinds, and error codes, as an `enum`, not as a list of `const` items. For a
  set of strings, define the enum and one method that returns each variant's
  string: `const fn as_str(&self) -> &'static str`. Define flags that combine
  with the `bitflags` crate. Keep related limits, sizes, and timeouts as
  `const` items of the module or type they belong to. Extend an existing list
  of constants in its own form, and mention that it could be an enum.
