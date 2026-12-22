---
paths:
  - "**/*.swift"
  - "**/*.m"
  - "**/*.mm"
  - "**/*.h"
trigger: glob
globs: "**/*.swift, **/*.m, **/*.mm, **/*.h"
description: "Swift, Objective-C, and Objective-C++ coding rules."
---

<!--
swift.md: Swift, Objective-C, and Objective-C++ rules from the global agent
instructions, loaded only when the agent works on files in those languages;
agents/README.md documents the mechanism. Claude Code reads only `paths`;
Antigravity reads `trigger`, `globs`, and `description` and silently drops the
rule if `trigger` is missing or invalid. Quote every glob that starts with
`*`. Keep the frontmatter free of comments.
-->

# Swift, Objective-C, and Objective-C++

* Swift follows the
  [Swift API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines/)
  and the [Google Swift Style Guide](https://google.github.io/swift/).
  The `.init(…)`, `self.`, and access-level rules below replace that guide's.
* Write Swift initialisers, enum cases, and static members without the type
  name: `.init(path: path)`, `.timeout`, and `case .timeout:`, not
  `FileMonitor(path: path)` or `DispatchTimeoutResult.timeout`. Where the
  context does not give the type, add a type annotation:
  `let monitor: FileMonitor = .init(path: path)`. Where the type has a static
  member for the value, use it instead of `.init()`: `.now`, `.zero`,
  `.infinity`, and the shared `.default`, `.main`, `.standard`, and `.current`
  instances, as in `let start: Date = .now`.
* Refer to every instance member with `self.` and every type member with
  `Self.`, in classes, structs, enums, actors, and their extensions:
  `self.path`, `self.reload()`, `Self.defaultPath`.
* Give every Swift `throws` its error type, which needs the Swift 6.0
  compiler in any language mode: `func run() throws(ProcessExecutionError)`,
  `{ () throws(ParseError) in … }`, and `do throws(ParseError) { … }`. This
  applies to public APIs too, although SE-0413 recommends untyped `throws`
  for most of them. Apply it to every declaration you write and to an untyped
  `throws` on a line you change. Where the code calls an API that throws
  `any Error` or another error type, catch the error and throw a case of the
  function's own error enum that keeps it as an associated value:
  `throw .launchFailed(error)`. A function that only passes on a closure's
  errors keeps `rethrows`.
* Write an access level on every Swift declaration and import that accepts
  one, `internal` included, and choose the most restrictive one its uses
  allow: `private`, `fileprivate`, `internal`, `package`, `public`, then
  `open`. Give a setter its own narrower level when its uses allow one:
  `public private(set) var count`. Put the level on each member of an
  extension, never on the extension. Imports take a level from the Swift
  6.0 compiler (SE-0409): `private import Foundation`.
* Group related Swift values in a named struct, not a tuple, in every return
  type, parameter, property, and collection element you define. Unpack a
  tuple that a library returns as soon as you receive it:
  `for (key, value) in dictionary`.
* Define Swift constants that are alternatives of one set, such as states,
  modes, and kinds, as an `enum`, not as a list of `let` constants, with a
  raw type where the values matter: `internal enum HeaderName: String`.
  Define flags that combine as an `OptionSet`. Keep related limits, sizes,
  and timeouts as `static let` constants of the type they belong to, or of a
  caseless enum where no type owns them. Extend an existing list of
  constants in its own form, and mention that it could be an enum.
* Objective-C follows the
  [Google Objective-C Style Guide](https://google.github.io/styleguide/objcguide.html).
* Write Objective-C and Objective-C++ with ARC, properties and dot syntax,
  literals and subscripting (`@[]`, `@{}`, `@()`, `array[0]`), lightweight
  generics (`NSArray<NSString *> *`), nullability annotations,
  `instancetype`, and `@import` modules.
* In Objective-C and Objective-C++, write `nil` for an object or block
  pointer, `Nil` for a `Class`, `[NSNull null]` for a null element in a
  collection, and for any other pointer `NULL` before C23 and `nullptr` from
  C23 and in Objective-C++. Write a `BOOL` as `YES` or `NO`, and a C or C++
  `bool` as `true` or `false`.
* In an Objective-C header, declare only the methods, properties, and
  protocol conformances that other files use, and declare the rest in the
  class extension in the `.m` file. Make a header property `readonly`, and
  redeclare it `readwrite` in the class extension, when only the class
  writes it. Write `@private`, `@protected`, `@package`, or `@public` before
  the instance variables of every block, choosing the most restrictive.
* Group related Objective-C values in a named struct, or in a class where
  they must be an object, not in an `NSArray` or `NSDictionary` with fixed
  positions or keys. In Objective-C++, do not use `std::pair` or
  `std::tuple` for them either.
* In Objective-C and Objective-C++, define constants that are alternatives of
  one set with `NS_ENUM`, error codes with `NS_ERROR_ENUM`, flags that
  combine with `NS_OPTIONS`, and a set of strings as constants of a typedef
  marked `NS_TYPED_ENUM`, not as a list of untyped constants or macros. Keep
  related limits, sizes, and timeouts as constants. Extend an existing list
  in its own form, and mention that it could be one of these types.
* Where an implementation uses a property's instance variable directly,
  write `@synthesize lastChangeTimes;`, never
  `@synthesize lastChangeTimes = _lastChangeTimes;`.
* Give classes, protocols, and exported functions the project's two- or
  three-letter prefix, which prevents name collisions in a language without
  namespaces. Name constants `UPPER_CASE`, without `k`.
* Leave one blank line after the line that opens an `@interface`,
  `@implementation`, or `@protocol`, and one before its `@end`.
* Order the declarations in an `@interface` and an `@implementation` as
  properties, initialisers followed by `dealloc`, class methods including
  factory methods, and instance methods, with one blank line between groups.
