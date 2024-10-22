XS is the language used for random map scripts, triggers, and AIs. It's a C-like language, so if you have experience with C, C++, JS, Dart, Java etc it should be pretty familiar to you. In fact it's so similar to C++ that you can use C++ syntax hilighting and even clang-format to auto-format your code.

This guide is targeted at people with some programming experience (any language is fine), who want more detail about XS.

# Types

* `int`: A 32-bit signed integer. That is, a whole number from `-2147483648` to `2147483647`.
* `float`: A 32-bit floating point number. That is, a number that can have a non-integer value, like `1.23`. Think of them like scientific notation numbers (eg 6.21×10⁵), with around 7 decimal places of precision.
* `bool`: A boolean value. Can only be `true` or `false`. The negate operator `!x` isn't supported, so use `x == false` instead.
* `vector`: A vector of 3 `float`s. Represents a position in 3D space, with an `x`, `y`, and `z` component. More details below.
* `string`: Text, like "Hello World!". More details below.

There are also arrays and classes, but we'll talk about them later. That's pretty much it for the type system. There are no pointers, and extremely limited references (see below).

# Variables

```c++
int x = 123;
```

* Variables are statically typed. That is, you have to declare their type when you create them, and their type never changes.
* Variables are scoped within whatever block they're declared in. That is, you can't access variables outside the `{ ... }` they're created in.
* All variables need an initializer. You can't just write `int x;`.
* Variables aren't allowed to alias other variables. That is, it's an error to declare a variable in an inner scope that has the name name as a variable in the outer scope.

# Control Flow

XS has the usual stuff:

```c++
// If/else statements.
if (x == 123) {
} else if (x == 456) {
} else {
}

// Old style for loops (no modern range-based for loops, aka for-each).
for (int i = 0; i < 10; i++) {
  // Note: If you're coming from C/C++, XS doesn't support ++i, only i++.
  if (i == 3) continue;  // Skip to the next iteration. Doesn't hit rmEchoInfo.
  rmEchoInfo("" + i);
  if (i == 8) break;     // Break out of the loop.
}

// While loops.
while (x == 123) {
}

// Switches, but the syntax is a bit odd.
switch (x) {
  case 123:
  case 456:  // Cases have fall-through.
  {
    // This case runs for both the x == 123 and x == 456 cases.
    // Cases *must* be enclosed in { braces }.
    // You don't need to break at the end of the block (though all the built-in
    // random map scripts seem to use break anyway).
  }
  case 789:
  {
    // The 123/456 cases *do not* fall-through to here.
  }
  default:
  {
    // Runs when x doesn't match any of the above cases.
  }
}

// Technically XS has goto statements, but if you use these the FBI will arrest
// you and your mother will cry. I'm not even going to write the syntax here.
```

# Functions

The function syntax is mostly the same as C++, except that all args *must* be given a default value (with a few exceptions that we'll get to later).

```c++
int addStuff(int x = 10, int y = 100) {
  return x + y;
}

int a = add(1, 2); // 3
int b = add(1);    // 101
int c = add();     // 110
```

There are some known bugs in the flow graph analysis:

```c++
// The compiler doesn't realize all these code paths return correctly.
bool isEven(int x = 0) {
  if (x % 2 == 0) {
    return true;
  } else {
    return false;
  }
}

// This version works fine.
bool isEven(int x = 0) {
  if (x % 2 == 0) {
    return true;
  }
  return false;
}
```

# References

# Vectors

# Strings

# Arrays

# Classes

# Arrays of classes
