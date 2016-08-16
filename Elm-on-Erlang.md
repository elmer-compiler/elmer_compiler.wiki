This page describe how `elmer` handles things like partial function application on Erlang.

# Module names

Modules in Elm start with uppercase letter and can contain the dot character. 
Module names like `List` get converted into the atom `'Elm.List'` (akin to Elixir)

# Variable names

In Erlang all variables start with an uppercase letter, so Elm variables like `x` get converted into `V_x`.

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

In Elm all functions can be partially applied, that is, you don't need to give it all arguments it expects,
and will return a partially applied function expecting just the missing arguments.

In Erlang, all functions have a fixed arity, there is no varargs functions in erlang. However you can pretty
much emulate having the function take a single array argument.

So any function you write in elm is then wrapped by elmer into a partially applied function.
Partial functions take a single argument: a list of values.

See [`elmer_runtime:partial/2`](https://github.com/elmer-compiler/elmer_runtime/blob/master/src/elmer_runtime.erl#L18)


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
    (elmer_runtime:partial(fun (v_x, v_y) ->
                                   ('Elm.Basics':'+'())([v_x, v_y])
                           end, 2))([2]).
```

As you can see, anonymous functions are wrapped in partial, and all calls are made
using a list of arguments so the partial application can do its magic.

Also from this example, you can see that `'Elm.Basics':'+'()` (the exposed `+` function from module `Basics`) is expected to already be called as any partial function (expecting a list of arguments)