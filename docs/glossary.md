# Glossary

This page collects the key terms used across the `trcks` documentation.

## Agent skill

A bundle of instructions, distributed alongside `trcks`,
that teaches coding agents how to use `trcks` for railway-oriented programming.
Every release of `trcks` ships its agent skill,
so it always matches your installed version of `trcks`.
See [installation instructions](setup.md#installing-the-trcks-skill-for-coding-agents)
for more details.

## `Awaitable` and `Coroutine`

[collections.abc.Awaitable][] is the broad type for anything
that can be awaited using `await`.
[collections.abc.Coroutine][] is a specific, narrower subtype
produced by `async def` functions.
In Python 3.13 and older, [asyncio.run][] requires a `Coroutine`, not just any `Awaitable`.
`trcks` provides helpers such as
[trcks.oop.BaseAwaitableWrapper.core_as_coroutine][] and
[trcks.fp.monads.awaitable_result.to_coroutine_result][] to convert an `Awaitable`
result into a `Coroutine`.

## Double-track

A value that is either a success or a failure, represented by
[trcks.Result][].
One track carries successful results forward;
the other carries information about failures.

## Higher-order function

A function that accepts a function as an argument,
returns a function, or both.
The `map*` helpers in `trcks` are higher-order functions.

## Homogeneous tuple

A `tuple[T, ...]` whose elements all share the same type,
processed individually by `trcks`.

## Mapping helper (or `map*` function)

A helper that lifts a plain function so that it operates on a
wrapped value ([trcks.oop][]) or becomes a pipeline step ([trcks.fp][]).
For example, [trcks.oop.ResultWrapper.map_success][] and
[trcks.fp.monads.result.map_success][] both apply a function to the success
value of a [trcks.Result][], leaving failures unchanged.
These helpers live in [trcks.oop][] classes and
in the modules under [trcks.fp.monads][].
Mapping and `tap` helpers also forward any extra positional and keyword
arguments to the given function, so a lambda or [functools.partial][] is not
needed just to bind an extra argument.

## Pipeline and `pipe`

A pipeline is a start value followed by zero or more compatible functions.
The `Pipeline*` type aliases in [trcks.fp.composition][] model pipelines
as tuples, and help static type checkers validate the compatibility of
the start value and the functions.
[trcks.fp.composition.pipe][] runs a pipeline by passing the
start value through each function in turn.

## Promotion

A transition from a simpler monad to a richer one.
For example, `trcks` can promote:

| From                          | To                                                                                     |
|-------------------------------|----------------------------------------------------------------------------------------|
| a plain value                 | [trcks.Result][], a homogeneous [tuple][], or [collections.abc.Awaitable][]            |
| [trcks.Result][]              | [trcks.AwaitableResult][], [trcks.ResultTuple][], or [trcks.AwaitableResultTuple][]    |
| a homogeneous [tuple][]       | [trcks.AwaitableTuple][] or [trcks.ResultTuple][]                                      |
| [collections.abc.Awaitable][] | [trcks.AwaitableTuple][], [trcks.AwaitableResult][], or [trcks.AwaitableResultTuple][] |
| [trcks.AwaitableResult][]     | [trcks.AwaitableResultTuple][]                                                         |
| [trcks.ResultTuple][]         | [trcks.AwaitableResultTuple][]                                                         |
| [trcks.AwaitableTuple][]      | [trcks.AwaitableResultTuple][]                                                         |

Like mapping helpers, promotion helpers are named `map*` or `tap*`.
Unlike helpers that stay within the same monad
(e.g. `map_success` and `tap_failure`),
they return a value wrapped in a different, richer type.

## Railway-oriented programming (ROP)

A design pattern for composing functions that may fail.
See the [motivation page](motivation/railway-oriented-programming.md)
for a full introduction.

## Short-circuiting

Once a step produces a failure, all subsequent `map*` steps
are skipped and the failure is carried through to the end of the
pipeline without further processing.

## Single-track

A plain Python value not wrapped in a success-or-failure type —
in other words, an ordinary Python value that carries no information
about whether an operation succeeded or failed.

## `Success`, `Failure`, and `Result`

The three generic types at the heart of `trcks`.
See [Tuple types provided by trcks](usage/tuple-types-provided-by-trcks.md)
for definitions and examples.

## `tap` and side effects

A side effect is an operation (such as logging or file I/O) that does
not change the value flowing through the pipeline.
The `tap*` helpers run a side effect and then return the original
value unchanged, keeping the pipeline intact.

## Widening and narrowing

Widening turns a [trcks.Success][] value or a [trcks.Failure][] value
into a [trcks.Result][] value.
The helpers [trcks.fp.monads.result.widen_success_to_result][] and
[trcks.fp.monads.result.widen_failure_to_result][] return their argument
unchanged, but with the static type widened to [trcks.Result][].
This helps static type checkers when a [trcks.Success][] value or
a [trcks.Failure][] value flows into a step that accepts
a [trcks.Result][] value.
Unlike promotion, widening stays within the same monad and
changes only the static type.
The helper [trcks.fp.monads.awaitable_result.widen_success_to_awaitable_result][]
returns an [trcks.AwaitableSuccess][] value unchanged,
but with the static type widened to [trcks.AwaitableResult][].
The helper [trcks.fp.monads.result_tuple.widen_successes_to_result_tuple][]
returns a [trcks.SuccessTuple][] value unchanged,
but with the static type widened to [trcks.ResultTuple][].
The helper
[trcks.fp.monads.awaitable_result_tuple.widen_successes_to_awaitable_result_tuple][]
returns an [trcks.AwaitableSuccessTuple][] value unchanged,
but with the static type widened to [trcks.AwaitableResultTuple][].

Narrowing is the reverse direction.
It narrows a [trcks.Result][] value to its [trcks.Success][] member
or to its [trcks.Failure][] member,
for example with an `if` statement or a `match` statement.
