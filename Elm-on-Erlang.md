This page describe how `elmer` handles things like partial function application on Erlang.


# Exposed values from modules

In Elm you can expose almost any value, for example

```elm
module Foo exposing (bar)

bar = 22
```

The `bar` value is bound to the constant `22`.
However in erlang, all you can export from inside modules are functions, so in `elmer`
the previous example becomes something like:


```erlang
-module('Elm.Foo')

-exports([ bar/0 ]).

bar() ->
  22.
```

# Functions

In Elm all functions can be partially applied, that is, you dont need to give it all arguments it expects,
and will return a partially applied function expecting just the missing arguments.

In Erlang, all functions have a fixed arity, there is no varargs functions in erlang, however you can pretty
much emulate having the function take a single array argument.

So any function you write in elm is then wrapped by elmer into a partially applied function.
Partial functions take a single argument, a list of values.

See `elmer_runtime:partial/2`


```elm
module Foo exposing (bar)

bar x y =
  (+) 2
```

becomes something like

```erlang
-module('Elm.Foo').

%% Note: the exported value is the partially applied function.
-export([ bar/0 ]).

bar() ->
  elmer_runtime:partial(..)
```