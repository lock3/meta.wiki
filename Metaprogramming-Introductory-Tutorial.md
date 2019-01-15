## Preface

This tutorial assumes experience with C++, some familiarity with
the general concept of static reflection, and the presence of a
compiler built from the
[feature/metaprogramming](https://gitlab.com/lock3/clang/tree/feature/metaprogramming)
branch.

## Background

We provide two header libraries for working with metaprograms:
- [expiremental/meta](https://gitlab.com/lock3/clang/blob/feature/metaprogramming/tools/libcppx/include/experimental/meta)
- [experimental/compiler](https://gitlab.com/lock3/clang/blob/feature/metaprogramming/tools/libcppx/include/experimental/compiler)

These libraries provide a number of functions to allow you to work with
compile time reflections, and to assist you in building metaprograms.

These functions are implemented via compiler intrinsics. Namely, `__reflect`
and `__reflect_mod`. There are currently virtually no safeguards around these
intrinsics, meaning you can and should expect to break things
if you use them directly.

The following two sections are intended for those with advanced use cases,
and those who need to work with reflections at a very low level, and cannot
accomplish their task using the functions we provide in our libraries.

As our implementation matures, and the libraries along with it,
this should become rare, unless the use case is writing a library
of your own based on these implementation details.

### reflect

`__reflect` is used for queries that obtain data from a reflection, and
will never modify a reflection.

Instrincs do not have to follow the rules of normal C++ functions,
and `__reflect` does not. `__reflect` is "overloaded" based on its
first argument -- the query -- with different return types.

As an example:
```
__reflect(query_is_class, refl); // returns `bool`
__reflect(query_get_type, refl); // returns `meta::info`
```

At the time of writing, all queries applicable to `__reflect`
imply one additional argument, of `meta::info` type. This
could change at some point in the future, resulting in a `__reflect`
call that looks something like the following:
```
__reflect(query_is_foo, refl, ignore_bar);
```

### reflect_mod

`__reflect_mod` is used for queries that modify a reflection in some way,
and unlike `__reflect` has one return type, `void`.

At the time of writing, all queries applicable to `__reflect_mod` imply
two additional arguments, one of `meta::info` type, and one which is
dependent on the query provided.

As an example:
```
__reflect_mod(query_set_access, refl, (unsigned) 0); // takes a `meta::info`, and an `unsigned int` corresponding to an enumerator
__reflect_mod(query_set_add_constexpr, refl, true);  // takes a `meta::info`, and a `bool` flag
```

Similar to `__reflect` this may be expanded in the future,
adding many additional arguments:
```
__reflect_mod(query_set_foo, refl, bar_1, bar_2, ..., bar_n);
```

## Reifiers

We provide a number of operators for reification. Reification can be thought
of as the inverse of reflection. Reification takes a reflection and turns
it back into a "program source thing".

### unqualid

`unqualid` allows for the formation of unqualified ids from any number of
string literals and integers. It will perform lookup to resolve the name
to a corresponding named entity.

As an example, if we wanted to create the following source:
```
int variable_1 = 0;
```

We could do that as follows:
```
int unqualid("variable_", 1) = 0;
```

`unqualid` can be used anywhere an unqualified id is valid. This means you can
use it not only in declarations, but in expressions. This means we can also
write code such as:
```
class x {
  int get_zero() { return 0; }
};

int foo() {
  x x_instance;
  return x_instance.unqualid("get_zero")();
}
```

### idexpr

`idexpr` similar to `unqualid` deals with names. However, `idexpr`
takes only one argument, a reflection of the named entity to use.

As an example, if we wanted to create the following source:
```
class x {
  int get_zero() { return 0; }
};

int foo() {
  x x_instance;
  return x_instance.get_zero();
}
```

We could do that as follows:
```
class x {
  int get_zero() { return 0; }
};

int foo() {
  x x_instance;
  return x_instance.idexpr(reflexpr(x::get_zero))();
}
```

It's important to note that, unlike `unqualid`, `idexpr` reification
does not perform lookup. To highlight the difference between the two
consider the following example:
```
int my_var = 0;

int return_local_var() {
  int my_var = 1;
  return idexpr(reflexpr(my_var));
}

constexpr meta::info my_var_reflection = reflexpr(my_var);

int return_global_var() {
  int my_var = 1;
  return idexpr(my_var_reflection);
}
```

If attempting to implement this same example using `unqualid`, we would be
unable to write the `return_global_var` function, as its lookup would always
result in use of the local variable, over the global variable.

### typename

`typename` is used to specify a type from a reflection.

As an example, let's say we wanted to create the following source:
```
int x = 0;
```

We could do that with a reflection of an entity of `int` type, or the
`int` type itself, like so:
```
typename(reflexpr(int)) x = 0;
```

### valueof

`valueof` allows extraction of the value of a reflection.

As an example, if we wanted to create the following logic:
```
int zero = 0;
```

We could do that as follows:
```
int zero = valueof(reflexpr(0));
```

This works with any reflection that has an associated
constexpr compatible value. For instance, if we have:
```
const int global_zero = 0;
```

We could also write the previous example as:
```
int zero = valueof(reflexpr(global_zero));
```

### templarg

`templarg` can be thought of as a combination of both `typename` and `valueof`
specifically for template arguments.

It will infer `typename` vs `valueof` behavior based upon the type of template
argument in the template declaration.

For instance, let's say you have a reflection:
```
constexpr int x = 0;
constexpr meta::info refl = reflexpr(x);
```

If provided the reflection to the following template via `templarg`:
```
template<typename T>
T get_T() {
  return T();
}

get_T<templarg(refl)>();
```

`templarg` will infer that what you want is:
```
get_T<int>();
```

Similarly, if you provided the reflection to the following template via
`templarg`:
```
template<int V>
int get_V() {
  return V;
}

get_V<templarg(refl)>();
```

`templarg` will infer that what you want is:
```
get_V<0>();
```

## Printing

We provide a number of intrinsics for printing. These run during constexpr eval.

### reflect_print

`__reflect_print` takes any number of string literals, and integers to be
printed during constexpr eval. It's worth noting there is an
implicit newline after printing.

### reflect_pretty_print

`__reflect_pretty_print` takes a reflection, then prints the equivalent source
code for the reflected entity.

Given the following source code:
```
int zero = 0;

consteval {
  __reflect_pretty_print(reflexpr(zero));
}
```

You can expect output similar to the following:
```
zero
```

### reflect_dump

`__reflect_dump` takes a reflection, then dump the AST for the reflected entity.

Given the following source code:
```
int zero = 0;

consteval {
  __reflect_dump(reflexpr(zero));
}
```

You can expect output similar to the following:
```
VarDecl 0x555561a83f70 <./example.cpp:5:1, col:12> col:5 referenced zero 'int' cinit
`-IntegerLiteral 0x555561a83fd0 <col:12> 'int' 0
```

## Constexpr Strings

Sadly, there is not yet a constexpr string implementation, this is being worked
on by another group. As an interim solution, we provide the
`__concatenate` intrinsic which concatenates any number of string literals,
and integers to be joined inside of a constexpr evaluation context.

For instance:
```
consteval const char* build_a_new_string() {
  const char* a = "foo";
  const char* b = "_";
  int c = 1;

  return __concatenate(a, b, c);
}
```

It's important to note this only works in constexpr evaluation, and there is no
code gen support for this. So, things like the following are invalid:
```
const char* build_a_new_string() {
  const char* a = "foo";
  const char* b = "_";
  int c = 1;

  return __concatenate(a, b, c);
}
```

## Fragments

A fragment can be thought of a snippet of "template code" in that, it's
code which is intended not to be executed, but to be injected, and
transformed into executeable code.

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

An metaprogram declaration, contains any number of statements, and can be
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

Now let's say we want an exact copy of function foo inside of namespace `b`.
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
say we wanted to instead inject a `constexpr` version of `foo`.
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
be applied to the same reflection. For instance, let's say namespace b follows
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
inside of `namespace a` that we want to make constexpr, and rename.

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

Then generate `namespace b`, where all the functions inside of `namespace a`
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

For instance, if we wanted to recreate `namespace b` from the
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
even to the point where it becomes necessary as a mater of practicality
to keep a code base maintainable.

Let's say our application architecture is a metaprogramming based component
system. That's to say we have some entities, composed of various components.
Our components are setup via fragments which include a data member
(the respective component object), and some delegating methods.

The choice to use metaprogramming was based on a decision to eliminate
boilerplate, and reduce oppertunities for developers to make small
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
entity confrom to our `moveable` concept, which is composed of both the
methods defined by the `position`, and `acceleration` components.

Many of our entities also implement a duplicated function for adjusting
their velocity.

So, we've decided to rememedy this by creating a new `moveable` fragment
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

Meaning, if we have an injection heirarchy similar to the following:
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


## Constexpr Memoized Fibonacci

```
const char* fib_prefix = "fib_";

consteval const char* fib_name_at_index(int target_index) {
  return __concatenate(fib_prefix, target_index);
}

template<int target_index>
consteval meta::info get_fib() {
  const char* target_name = fib_name_at_index(target_index);
  return reflexpr(unqualid(target_name));
}

template<int target_index, int target_value>
consteval void gen_fib_with_value() {
  -> __fragment namespace {
    constexpr int unqualid(fib_name_at_index(target_index)) = target_value;
  }
}

template<int target_index>
consteval void gen_fib() {
  if (get_fib<target_index>())
    return;

  // Create any missing declarations.
  if (get_fib<target_index - 1>())
    return gen_fib<target_index - 1>();

  meta::info n_1 = get_fib<target_index - 1>();
  meta::info n_2 = get_fib<target_index - 2>();

  constexpr int value = valueof(n_1) + valueof(n_2);
  gen_fib_with_value<target_index, value>();
}

template<int target_index>
consteval meta::info gen_fib() {
  const char* target_name = fib_name_at_index(target_index);

  // Call gen_fib_el to recursively create the reflection.
  -> gen_fib_el<target_index>();
}

consteval {
  // Seed fib values 1, and 2
  -> gen_fib_with_value<1, 1>();
  -> gen_fib_with_value<2, 1>();

  // Gen fib values 3 - 5
  -> gen_fib<5>();
}
```
