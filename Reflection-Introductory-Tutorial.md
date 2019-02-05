## Preface

This tutorial assumes experience with C++, and the presence of a compiler built
from either the
[feature/reflect](https://gitlab.com/lock3/clang/tree/feature/reflect)
or
[feature/metaprogramming](https://gitlab.com/lock3/clang/tree/feature/metaprogramming)
branch.

Note: If you are only looking to experiment a bit with the compiler, and go
through these examples, you can use
[Compiler Explorer](https://cppx.godbolt.org/) which is updated on a nightly
basis, against `feature/metaprogramming`, and can be used with minimal effort.

## Background

We provide two header libraries for working with reflection:
- [expiremental/meta](https://gitlab.com/lock3/clang/blob/feature/reflect/tools/libcppx/include/experimental/meta)
- [experimental/compiler](https://gitlab.com/lock3/clang/blob/feature/reflect/tools/libcppx/include/experimental/compiler)

These libraries provide a number of functions to allow you to work with
compile time reflections.

*Note:* If your compiler is built against `feature/metaprogramming` rather
than `feature/reflect` you will see additional functions for working
with metaprograms.

### Example Preface

All complete examples unless otherwise specified are assumed to begin with:

```
#include <experimental/meta>
#include <experimental/compiler>

using namespace std::experimental;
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
struct x {
  int get_zero() { return 0; }
};

struct foo() {
  x x_instance;
  return x_instance.unqualid("get_zero")();
}
```

### idexpr

`idexpr` similar to `unqualid` deals with names. However, `idexpr`
takes only one argument, a reflection of the named entity to use.

As an example, if we wanted to create the following source:
```
struct x {
  int get_zero() { return 0; }
};

int foo() {
  x x_instance;
  return x_instance.get_zero();
}
```

We could do that as follows:
```
struct x {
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
