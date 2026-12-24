---
paths:
  - "**/*.py"
  - "**/*.pyi"
trigger: glob
globs: "**/*.py, **/*.pyi"
description: "Python coding rules for writing and reviewing Python code."
---

<!--
python.md: Python rules from the global agent instructions, loaded only when
the agent works on Python files; agents/README.md documents the mechanism.
Claude Code reads only `paths`; Antigravity reads `trigger`, `globs`, and
`description` and silently drops the rule if `trigger` is missing or invalid.
Quote every glob that starts with `*`. Keep the frontmatter free of comments.
-->

# Python

* Follow [PEP 8](https://peps.python.org/pep-0008/) and the
  [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html),
  including its docstring format (`Args:`, `Returns:`, `Raises:`).
* Annotate every parameter, return value, module-level and class attribute,
  and each local variable that takes `Final` or whose type the checker cannot
  infer. Leave no errors from the project's type checker.
* Declare every module-level, class, instance, and local variable that is not
  reassigned as `Final[<type>]`, even where the checker could infer the type:
  `timeout: Final[float] = 2.5`. Never write `Final` without a type; where the
  exact literal type is needed, write `Final[Literal["r"]]`. Mark classes and
  methods with `@typing.final`, by the `final` rule in the Code section of the
  global instructions.
* Give dataclass fields `Final[<type>]` too, even when the class is
  `frozen=True`. Write a class constant of a dataclass as
  `ClassVar[Final[int]]`, or as `ClassVar[int]` before Python 3.13, because
  `Final[int]` alone declares a field there. In any other class, write
  `Final[int]` without `ClassVar`.
* Leave `Final` off where a type checker may reject it: parameters, return
  types, type arguments such as `list[Final[int]]`, assignments in a loop body,
  local names declared without a value, attributes first assigned outside
  `__init__`, and the members of a `NamedTuple`, `TypedDict`, `Protocol`, or
  enum.
* `Final` prevents reassignment, not mutation. Give a value that is never
  mutated a read-only type as well: `Final[tuple[str, ...]]`,
  `Final[frozenset[str]]`, `Final[Sequence[str]]`, or
  `Final[Mapping[str, int]]`.
* Pass arguments by keyword wherever the function accepts them, except in
  obvious calls: `connect(host, port, timeout=2.5, retry=False)`. An argument
  may stay positional when it is the only one and the function's name explains
  it, `load(path)`; when the arguments have a well-known order, `Point(3, 4)`;
  or when it is a variable with the same name as its parameter, such as `host`
  above. Always name any other optional argument, a literal `True`, `False`,
  or `None`, and a literal number outside a well-known order.
* Positional arguments are also allowed in code that a profile shows to be
  hot, because keyword calls are slower. Give that reason in a comment.
* Group related values in a `@dataclasses.dataclass` or a
  `typing.NamedTuple`, not a plain tuple, in every return type, parameter,
  attribute, and container element you define. Unpack a tuple that a library
  returns as soon as you receive it: `for key, value in mapping.items()`.
* Define constants that are alternatives of one set, such as states, modes,
  kinds, and error codes, as an `enum.Enum`, not as a list of `Final` names.
  Use `enum.IntEnum`, or `enum.StrEnum` from Python 3.11, only where the
  members must also work as integers or strings, and `enum.Flag` for flags
  that combine. Keep related limits, sizes, and timeouts as `Final`
  constants of the module or class they belong to. Extend an existing list
  of constants in its own form, and mention that it could be an enum.
* Write an absent value as `None`, and test for it with `is None` and
  `is not None`, never `==` or `!=`.
* Prefix with `_` every module-level name, attribute, and method that is not
  used outside its module or class, and list a module's public names in
  `__all__` when other modules import it.
