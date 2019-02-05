## Preface

This tutorial assumes that you're familiar with our implementation of static
reflection. If that is not the case, or you need to brush up, you can find our
static reflection tutorial [here](Reflection-Introductory-Tutorial).

Additionally, this tutorial assumes the presence of a compiler built from the
[feature/metaprogramming](https://gitlab.com/lock3/clang/tree/feature/metaprogramming)
branch.

Note: If you are only looking to experiment a bit with the compiler, and go
through these examples, you can use
[Compiler Explorer](https://cppx.godbolt.org/) which is updated on a nightly
basis, against `feature/metaprogramming`, and can be used with minimal effort.

## Background

We provide expanded versions of our two header libraries for working with
reflection, so that they are better suited for metaprograms:
- [expiremental/meta](https://gitlab.com/lock3/clang/blob/feature/metaprogramming/tools/libcppx/include/experimental/meta)
- [experimental/compiler](https://gitlab.com/lock3/clang/blob/feature/metaprogramming/tools/libcppx/include/experimental/compiler)

These libraries provide a number of functions to allow you to work with
compile time reflections, and to assist you in building metaprograms.

### Example Preface

All complete examples unless otherwise specified are assumed to begin with:

```
#include <experimental/meta>
#include <experimental/compiler>

using namespace std::experimental;
```

## Fragments

A fragment can be thought of a snippet of "template code" in that, it's
code which is intended not to be executed, but to be injected, and
transformed into executable code.

All fragments support implicit capture of variables in their enclosing context
-- this allows a degree of customization to a fragment. All fragments can
similarly, take any number of elements that would be found in their context
traditionally. For instance, anything valid inside of a namespace,
is valid inside of a namespace fragment.

Currently we have support for most forms of namespace, and class fragments.

### Namespace Fragment

A namespace fragment can be declared as follows, with or without a name:
```
__fragment namespace {
};

__fragment namespace a {
};
```

### Class Fragment

A class fragment can be declared as follows, with or without a name:
```
__fragment class {
};

__fragment class a {
};

__fragment struct {
};

__fragment struct a {
};
```

As with a normal class, the choice between class and struct controls only
the default access level of the contents. That's to say things injected
from a class fragment will implicitly have private access, and things injected
from a struct fragment will implicitly have public access.

## Injection

At the core of C++ metaprogramming, you're simply generating new code. A C++
metaprogram cannot modify an existing declaration. That's to say, if you
declare a global variable:
```
int foo = 0;
```

There is no way for a metaprogram to change `foo`. _However_, a metaprogram
can reflect upon `foo`, and apply a modifier to it, allowing you to generate,
new code _based off of_ `foo`.

There are two ways to inject code. A metaprogram declaration paired with an
injection statement, and an injection declaration.

### Metaprogram Declaration & Injection Statements

A metaprogram declaration, looks like the following:
```
consteval {
  ...
}
```

A metaprogram declaration, contains any number of statements, and can be
thought of as a special consteval function which does not take arguments,
and which is automatically executed.

To inject code using a metaprogram declaration, you must use an
injection statement. An injection statement can accept either a
reflection, or a fragment.

As an example, this might look like the following:
```
consteval {
  meta::info foo_reflection = reflexpr(foo);
  -> foo_reflection;
}
```

### Injection Declaration

An injection declaration, looks like the following:
```
consteval -> ...;
```

An injection declaration can be thought of as a shorthand for
a metaprogram declaration paired with an injection statement.

For instance, we could rewrite the Metaprogram Declaration
example more concisely as:
```
consteval -> reflexpr(foo);
```

## Declaration Cloning

### Unmodified Declaration Cloning

Cloning a declaration without modification is perhaps the simplest of
all possible metaprograms. Take the following source code:
```
namespace a {
  int foo() { return 0; }
}
```

Now let's say we want an exact copy of function `foo` inside of namespace `b`.
So the equivalent code that we want to write a metaprogram for would be:
```
namespace a {
  int foo() { return 0; }
}

namespace b {
  int foo() { return 0; }
}
```

Our metaprogram using the simplest option -- the injection declaration -- would
look as follows:
```
namespace a {
  int foo() { return 0; }
}

namespace b {
  consteval -> reflexpr(a::foo);
}
```

### Modified Declaration Cloning

Building on the previous example, and adding a level of complexity. Let's
say we wanted to instead inject a constexpr version of `foo`.
To do this easily, we'll use the `experimental/meta` library.

So plainly stated, what we intend to do is generate code equivalent to
the following:
```
namespace a {
  int foo() { return 0; }
}

namespace b {
  constexpr int foo() { return 0; }
}
```

Since we need to make modifications to our reflection, the injection declaration
is poorly suited. Instead, we'll use a metaprogram declaration, and an injection
statement.

```
namespace a {
  int foo() { return 0; }
}

namespace b {
  consteval {
    meta::info foo_reflection = reflexpr(a::foo);
    meta::make_constexpr(foo_reflection);
    -> foo_reflection;
  }
}
```

While it may seem obvious, it's important to note, multiple modifications can
be applied to the same reflection. For instance, let's say namespace `b` follows
a convention where all constexpr functions have a `constexpr_` prefix.

We want code equivalent to the following:
```
namespace a {
  int foo() { return 0; }
}

namespace b {
  constexpr int constexpr_foo() { return 0; }
}
```

We can easily achieve this by using a combination of the `__concatenate`
intrinsic and a few `experimental/meta` functions.

```
namespace a {
  int foo() { return 0; }
}

namespace b {
  consteval {
    meta::info foo_reflection = reflexpr(a::foo);
    meta::make_constexpr(foo_reflection);

    const char* existing_name = meta::get_name(foo_reflection);
    meta::set_new_name(foo_reflection, __concatenate("constexpr_", existing_name));

    -> foo_reflection;
  }
}
```

### Modified Declaration Cloning with Iteration

Making a copy of single declaration with a few modifications is neat, and
allows our code base to be more DRY. However, maybe there are many functions
inside of namespace `a` that we want to make constexpr, and rename.

So we want to take a namespace that looks like the following:
```
namespace a {
  double pi = 3.14;

  int foo_1() { return 1; }
  int foo_2() { return 2; }
  ...
  int foo_n() { return n; }
}
```

Then generate namespace `b`, where all the functions inside of namespace `a`
are cloned, and made constexpr, but _only_ the functions.

So we want code equivalent to the following:
```
namespace a {
  double pi = 3.14;

  int foo_1() { return 1; }
  int foo_2() { return 2; }
  ...
  int foo_n() { return n; }
}

namespace b {
  constexpr int constexpr_foo_1() { return 1; }
  constexpr int constexpr_foo_2() { return 2; }
  ...
  constexpr int constexpr_foo_n() { return n; }
}
```

We can achieve that as follows:
```
namespace a {
  double pi = 3.14;

  int foo_1() { return 1; }
  int foo_2() { return 2; }
  ...
  int foo_n() { return n; }
}

namespace b {
  consteval {
    meta::range namespace_a_range(reflexpr(a));
    for (meta::info element : namespace_a_range) {
      if (!meta::is_function(element))
        continue;

      meta::make_constexpr(element);

      const char* existing_name = meta::get_name(element);
      meta::set_new_name(element, __concatenate("constexpr_", existing_name));

      -> element;
    }
  }
}
```

## Fragment Injection

### Basic Fragment Injection

Fragment injection is very similar to declaration cloning. However,
there are a few key differences. Namely, fragments do not support modifiers,
and fragments inject their enclosed contents. That is to say that, for instance,
when you inject a class fragment, you are not injecting a class, but, you are
instead injecting the members defined in that class fragment.

Let's say we want to create a metaprogram that will generate code equivalent to
the following:

```
class a {
public:
  int foo() { return 0; }
};
```

We can do that simply using an injection declaration as follows:
```
class a {
  consteval -> __fragment class {
  public:
    int foo() { return 0; }
  };
};
```

It's worth noting, we could also choose to implement this slightly differently
using a struct fragment which implicitly gives public access to its members:
```
class a {
  consteval -> __fragment struct {
    int foo() { return 0; }
  };
};
```

### Fragment Injection with Captures

We can also write the previously example slightly differently using a capture.
To do this, we will need a metaprogram declaration, paired with an
injection statement.

```
struct a {
  consteval {
    int my_captured_return_value = 0;

    -> __fragment struct {
      int foo() { return my_captured_return_value; }
    };
  }
};
```

At the moment, there is no way to specify alternative capture modes, and
all captures are by value.

### Fragment Injection with Captures and Iteration

Similar to iteration with declaration cloning, we can perform iteration
with fragment injection.

For instance, if we wanted to recreate namespace `b` from the
Declaration Cloning with Iteration example:
```
namespace b {
  constexpr int constexpr_foo_1() { return 1; }
  constexpr int constexpr_foo_2() { return 2; }
  ...
  constexpr int constexpr_foo_n() { return n; }
}
```

We can do that as follows. Let's say given an `n` value of `200`:
```
namespace b {
  consteval {
    const char* base_name = "constexpr_foo_";

    for (int i = 1; i <= 200; ++i) {
      -> __fragment namespace {
        constexpr int unqualid(base_name, i)() {
          return i;
        }
      };
    }
  }
}
```

## Nested Metaprograms

With more complex metaprograms, it may become useful to use nesting, perhaps
even to the point where it becomes necessary as a matter of practicality
to keep a code base maintainable.

Let's say our application architecture is a metaprogramming based component
system. That's to say we have some entities, composed of various components.
Our components are setup via fragments which include a data member
(the respective component object), and some delegating methods.

The choice to use metaprogramming was based on a decision to eliminate
boilerplate, and reduce opportunities for developers to make small
mistakes that cause large problems.

Our code base currently looks something like what follows:

```
class entity_a {
  consteval -> position_component_fragment;
  consteval -> acceleration_component_fragment;
  consteval -> inventory_component_fragment;

  void adjust_velocity(...);
  ...
};

class entity_b {
  consteval -> position_component_fragment;
  consteval -> acceleration_component_fragment;
  consteval -> stopwatch_component_fragment;

  void adjust_velocity(...);
  ...
};

...
```

Since adopting metaprograms for setting up our components, we've noticed a
reduction in errors, however, our developers frequently intend to make an
entity conform to our `moveable` concept, which is composed of both the
methods defined by the `position`, and `acceleration` components.

Many of our entities also implement a duplicated function for adjusting
their velocity.

So, we've decided to remedy this by creating a new `moveable` fragment
using nested injection.

```
constexpr moveable_composite_component_fragment = __fragment class {
  consteval -> position_component_fragment;
  consteval -> acceleration_component_fragment;

  void adjust_velocity(...);
};
```

This allows our developers to rewrite our existing entities more simply, and
create new entities with slightly less code, giving a reduction in
our hypothetical development time. It also gives us a new place for the
duplicated `adjust_velocity` function, helping us with our goal of DRYing up
the code.

Our codebase is now structured as follows:

```
class entity_a {
  consteval -> moveable_composite_component_fragment;
  consteval -> inventory_component_fragment;
  ...
};

class entity_b {
  consteval -> moveable_composite_component_fragment;
  consteval -> stopwatch_component_fragment;
  ...
};

...
```

### Order of Injection with Nesting

The order in which injection are executed, is the order that
injection statements are encountered, in a depth first manor.

Meaning, if we have an injection hierarchy similar to the following:
```
- Target Class
 \
  |- Injection A
  |- Injection B
  | \
  |  |- Injection C
  |
  |- Injection D
```

Or in words, given a situation where `A`, `B`, and `D` are injected
into `Target Class`, where `B` has a nested injection `C`.

The order of injection will be `A`, `B`, `C`, `D`.
