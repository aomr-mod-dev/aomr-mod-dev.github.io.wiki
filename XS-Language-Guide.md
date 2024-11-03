XS is the language used for random map scripts, triggers, and AIs. It's a C-like language, so if you have experience with C, C++, JS, Dart, Java etc it should be pretty familiar to you. In fact it's so similar to C++ that you can use C++ syntax hilighting and even clang-format to auto-format your code.

This guide is targeted at people with some programming experience (any language is fine), who want more detail about XS.

# XS Script Types

The game uses XS for three different things:
1. Triggers (`tr`)
2. Random Maps (`rm`)
3. Computer player AI (`ai`)

All three can access many shared engine functions (notably, those prefixed `kb` and `xs`), but each can also access a specific subset of engine functions, prefixed with the two letters in the list above.

The engine also defines many constants which can be freely used in scripts without needing to be defined. The exact set of these provided for each script type is slightly variable. See the Generate*Constants flags in the [dev guide](https://github.com/aomr-mod-dev/aomr-mod-dev.github.io/wiki/Development-Environment).

Random map scripts run entirely during the loading screen of the map. Triggers and AI scripts run during the game.

# Language

## Types

* `int`: A 32-bit signed integer. That is, a whole number from `-2147483648` to `2147483647`. These values freely over/underflow if exceeded. Hexadecimal int literals, eg `0xFFFF`, are not supported.
* `float`: A 32-bit floating point number. That is, a number that can have a non-integer value, like `1.23`. Think of them like scientific notation numbers (eg 6.21×10⁵), with around 7 decimal places of precision. You can also write floats in scientific notation, like `6.21e5`.
* `bool`: A boolean value. Can only be `true` or `false`.
* `vector`: A vector of 3 `float`s. Represents a position in 3D space, with an `x`, `y`, and `z` component. More details below.
* `string`: Text, like "Hello World!". More details below.

Certain types can be converted implicitly, for instance, the following is valid, despite `xsGetTimeMS` being a function that returns an `int`.
```c++
string s = "Game time: " + xsGetTimeMS();
```

Explicit type conversions between the above types can be performed with a series of standard functions, for instance `xsIntToString`.

There are also arrays and classes, but we'll talk about them later. That's pretty much it for the type system. There are no pointers, and extremely limited references (see below).

## Variables

```c++
int x = 123;
```

* Variables are statically typed. That is, you have to declare their type when you create them, and their type never changes.
* Variables are scoped within whatever block they're declared in. That is, you can't access variables outside the `{ ... }` they're created in. A variable declared outside all `{ ... }` blocks is called a global variable, and is accessible throughout the script.
* All variables need an initializer. You can't just write `int x;`.
* Global variables must have constant initializers (same for class members, but we'll get to that later). For example initializing a global variable to `123` is ok, but initializing it to `someFunction(123)` is not ok. Variables inside functions or rules can have non-const initializers.
* Variables aren't allowed to alias other variables. That is, it's an error to declare a variable in an inner scope that has the same name as a variable in the outer scope.
* Variables can be declared constant: `const int x = 123;`. Const variables can't be modified later. By convention, built in constants are prefixed with `c` (eg `cPi`). Const variables need const initializers, just like globals (for this reason, and the fact that XS's constness is shallow, it's a bit pointless and dangerous to make a const array or class variable).
* Inside functions, variables can be declared static: `static int x = 123;`. Static variables retain their value between function calls rule activations. They essentially work like global variables.
* Global variables can be declared external: `extern int x = 123;`. External variables are accessible from other scripts that [include](https://github.com/aomr-mod-dev/aomr-mod-dev.github.io/wiki/XS-Language-Guide#include) this script.

## Control Flow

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

There is no protection against infinite loops. An infinite loop in an AI or trigger script will typically cause the game simulation to "pause" but still permit moving around the map and interacting with the UI, much like a network drop in multiplayer.

## Functions

The function syntax is mostly the same as C++, except that all args *must* be given a default value (with a few exceptions that we'll get to later).

```c++
int addStuff(int x = 10, int y = 100) {
  return x + y;
}

int a = add(1, 2); // 3
int b = add(1);    // 101
int c = add();     // 110
```

* Functions are lexically scoped. That means you can't call a function until after the point in the file where it's declared. Another way of thinking about this is that the compiler reads a script line-by-line, and will not search for a later definition of the function.
* Functions may call themselves recursively, but be careful of infinite recursion. If your recursion depth goes past around 1000 nested calls, you'll get a stack overflow error and your game will crash.
* Functions are always effectively extern. You can access them from other scripts without writing `extern`.
* Lexical scoping is problematic if you want to write two mutually recursive functions (eg function A calls function B which calls function A again). XS doesn't have C-style forward declarations. Instead the way to solve this case is the `mutable` keyword.

### Mutable Functions

A function declared with the `mutable` keyword can be overwritten by another definition further along in the script source, or in a different script file. The later definition does _not_ need to use `mutable`. The two main use cases of this are function overrides, and mutual recursion.

Function overrides allow built in functionality to be overridden by user scripts. For example, in random map scripts, the `applySuddenDeath` function is defined in a core library, and deletes all the settlements etc. During map generation, another part of the core libraries calls this function if sudden death mode is enabled. But this mode doesn't work for certain maps (eg Nomad), so `applySuddenDeath` is declared `mutable`, so that random map scripts can override it if the default behavior doesn't make sense:

```c++
// From nomad.xs:
mutable void applySuddenDeath()
{
   // Override and do nothing here for Sudden Death.
}
```

To implement mutually recursive functions, declare some of them mutable to break the reference cycles, then override them to fill in the real implementation:

```c++
mutable int recursiveB(int x = 0) { return 123; }
mutable int recursiveC(int x = 0) { return 456; }

int recursiveA(int x = 0) {
  if (x <= 1) return x;
  return recursiveB(x - 1) + recursiveC(x - 2);
}

int recursiveB(int x = 0) {
  if (x <= 1) return x;
  return recursiveC(x - 1) + recursiveA(x - 2);
}

int recursiveC(int x = 0) {
  if (x <= 1) return x;
  return recursiveA(x - 1) + recursiveB(x - 2);
}
```

To be clear, you don't need to do this for a solitary recursive function, because the function is considered defined as soon as its declaration line has been read by the compiler, so it's available inside the function's body.

### Function Gotchas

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

## Operators

XS supports the usual operators:

* `+`: also used for string concatenation
* `-`: subtract (`x - y`) or negate (`-x`)
* `*`
* `/`: for ints this rounds down to the nearest int
* `%`: modulo, returns the remainder after integer division
* `==`: Equality check, `x == y` returns true if `x` and `y` have the same value. Careful not to write `x = y`, which assign's `y`'s value to `x`.
* `!=`: Not equal
* `>`, `<`, `>=`, `<=`: Greater than, less than, greater than or equal, and less than or equal
* `&&`: logical and
* `||`: logical or
* `!`: logical not (note: it has been reported that this operator isn't supported, but that bug appears to be fixed)
* `&`: bitwise and
* `|`: bitwise or
* `^`: bitwise xor
* `<<`: bitshift left
* `>>`: bitshift right
* Logical ternary: `condition ? value_if_true : value_if_false`

There are assignment variants of most of these operators: `x *= 3;` is equivalent to `x = x * 3;`.

There's also the increment and decrement operator: `x++;` is equivalent to `x += 1;`, and `x--;` is equivalent to `x -= 1;`. The prefix increment, `++x;`, is not supported.

Bitwise not, `~x`, is not supported, but you can emulate it with `(x ^ -1)`.

## References

Most types are passed by value, which means a fresh copy of the value is made whenever you pass it to a function or store it in a variable:

```c++
int a = 1;
int b = a;
a = 2;  // b is still 1, because it copied a by value, so changing a afterwards does not affect b.
```

A function can be made to accept variables by reference, which allows them to modify the passed copy regardless of what they return:

```c++
// When accepting an argument by reference, no default value is needed (in fact it's an error to provide one).
void tripleByRef(ref int x) {
  x *= 3
}

void tripleByValue(int y = 0) {
  y *= 3;
}

int a = 123;
tripleByValue(a);
// a is still 123 at this point, because its value was copied when it was passed to y.
tripleByRef(a);
// a is now 369, because it was passed to x by reference, so changes to x affected a.

// You can only pass variables by reference. It's an error to try to pass a value to a ref argument.
tripleByValue(42);  // Ok
tripleByRef(42);    // ERROR
```

## Vectors

Vectors are a collection of 3 `float`s. The components of a vector, `v`, can be referenced using `v.x`, `v.y` and `v.z` respectively.

These are most commonly used as position vectors in the game's 3D space. In Age of Mythology, Y is used as the vertical axis. It can quite frequently be ignored as most objects manage their own height and much of the game's functionality (eg movement and attack range) does not respect the Y axis at all. With the map at default rotation, the bottom corner of the map is the coordinate system origin, heading "northeast" is the +X axis, and heading "northwest" is the +Z axis. Note that this means all negative vectors are off the bottom edges of the map.

The engine defines the following constants, which can be useful default values for function arguments:
```c++
const vector cInvalidVector = vector(-1.0, -1.0, -1.0);
const vector cOriginVector = vector(0.0, 0.0, 0.0);
const vector cXAxisVector = vector(1.0, 0.0, 0.0);
const vector cYAxisVector = vector(0.0, 1.0, 0.0);
const vector cZAxisVector = vector(0.0, 0.0, 1.0);
```

While all negative vectors are off the edge of the map, so it's usually safe to define (-1, -1, -1) as the "invalid vector", it's very common when doing vector math to have negative vectors during your calculations. But as long as you're not passing such vectors to functions that check for `cInvalidVector`, there's no harm in treating (-1, -1, -1) as an ordinary vector. Besides, most vector math you'll need to do in XS scripts is 2D, so you can just set the y component to 0, and avoid `cInvalidVector` entirely.

Vectors support most of the arithmetic operators, eg `u + v`. The `xs` functions contain many utilites for vector math, so check the documentation. Some of these functions can be accessed with `.` as if they were class methods.
<!-- TODO: which? -->

## Strings

* Strings can be built from literals, `"Hello"`, or by concatenation, `"Hello " + "World"` -> `"Hello World"`.
* Other types will be implicitly converted to strings during concatenation if possible, `"Hello " + 123` -> `"Hello 123"`. Ints, floats, bools, and vectors can all be implicitly converted. Arrays and classes cannot.
* The max string length allowed by the engine is 255 characters.
* String comparison is *case insensitive*. `"Hello" == 'hello'` returns `true`.
* You can find a string's length using `xsStringLength(s)`, and there are a bunch of other string utilities in the `xs` functions.
* You can get a character from a string using `xsStringCharAt(s, i)`, but there's no `char` type, so this returns another string. Like array indexes, the string indexes start at 0 and o up to length - 1. If you ask for a char outside that range you'll get an empty string back.

## Floats

32 bit floats can take values between about ±3.4×10³⁸. Since they only have about 7 decimals of precision, they cannot represent all integers in this range. They can exactly represent all ints up to ±2²⁴, or around 16 million.

<!-- TODO: what exactly causes these? some of them get output as eg "-nan(ind)" - doing undefined operations with eg pow and log may be able to produce these -->

Floats can also take take the special values, but you can't directly write these in your source code as literals:
* `inf`
* `-inf`
* `nan`
* `-nan`

These values do not seem to be very useful but can be returned from performing mathematical operations with undefined results, like `sqrt(-1)`. Interestingly, dividing a float by 0 doesn't give `inf` or `nan`, but `cMaxFloat` which is about `3.4×10³⁸` (even `-1.0 / 0.0` and `0.0 / 0.0` give this result (incidentally, for ints these all return 134217727 or 2²⁷-1)).

## Arrays

An array is an ordered list of objects stored consecutively in memory. Like most languages, arrays in XS use 0-based indexing, which means the first element of the array is at index 0, and the last one is at length - 1. A typical array variable declaration looks like this:

```c++
int[] myArray = new int(0, 0);
```

`int[]` means "array of ints" (just add `[]` to the element type), and `new int(0, 0)` creates the array. The first arg of the constructor is the initial size of the array (so in this case it's creating an empty array), and the second arg is the initial value all the elements should have (for non-empty arrays). So `new int(3, 7)` creates an array containing `[7, 7, 7]`. For arrays of classes you only specify the size (the values are always initialized to the special `default` value), but arrays of classes get their own section below. There's no array literal syntax in XS.

A declaration like that only works inside a function or rule body. If you're declaring a global variable or a class member, you have to initialize them to a special value, `default`. The reason for this is that global variables and class members must have const initializers, and `new int(0, 0)` is not const (since it returns a different array each time).

```c++
int[] myArray = default;
```

Before it can be used, an array declared this way *must* be initialised (eg, initialize global variables at the start of your program):

```c++
myArray = new int(0, 0);
```

*WARNING:* `default` is actually an internal global array that's empty. Nothing is stopping you from adding to that array. This leads to very common bug where every global or class member array variable you forget to initialize is pointing to *the same default array*. This causes all sorts of confusing results, as every change to any of these variables affects all of them. So it's critical to initialize all your global or class member array variables to `new ...`.

Arrays in XS are growable. You can add elements to them using `array.add(value)`. You can query the array's size using `array.size()`.

Some usage:

```c++
int[] array = new int(0, 0);
array.add(50);
array.add(100);
array.add(150);

a[1] = 1000;  // Overwriting the 100.

// Loop over all items and output them.
for (int i = 0; i < array.size(); i++) {
  rmEchoInfo("" + array[i]);  // Outputs "50", then "1000", then "150".
}
```

Negative indexes or indexes the beyond array's current size (index < 0 or index >= `array.size()`) are will throw a runtime error in debug mode, and return a default value when the debugger isn't enabled.

Passing an array to a function argument will make a copy of the array. This can be confusing if you have experience with other languages, since most languages pass arrays by reference, and is inefficient for large arrays. So if you're writing a function that takes an array, it's generally best to declare it as reference arg. If you need to take an array argument by value, you must give it a default value of `default`.

```c++
void arrayByValue(int[] b = default) {
  b[0] = 123;
}

void arrayByReference(ref int[] c) {
  c[1] = 456;
}


int[] a = new int(2, 0);  // [0, 0]
arrayByValue(a);          // [0, 0] because b is a *copy* of a
arrayByReference(a);      // [0, 456] because c is the *same array* as a
```

Arrays have the following functions:

* `int array.add(type value)` - Appends `value` to the end of `array`. Increases the array's size by 1. Returns the index at which the element was added.
* `int array.size()` - Returns the size of the array - due to being zero-indexed the highest index is (size-1).
* `void array.resize(int newSize, type initialValue)` - Change the size of an array. If `newSize` is smaller than its current size, values beyond the new end of the array are removed. If `newSize` is larger than its current size, new empty elements are filled with `initialValue`. `initialValue` is not supported for arrays of classes.
* `int array.find(type value)` - Return the index of the first occurrence of `value` in the array, or -1 if not found. Not valid for arrays of classes.
* `int array.uniqueAdd(type value)` - Appends `value` to the end of `array` but only if the array did not contain this value already. Returns the index at which the element was added, or the index of the already existing `value` if one was found. Not valid for arrays of classes.
* `void array.insert(int index, type value)` - Inserts `value` at `index`, shifting all the elements that were at index to size-1 one slot to the right.
* `void array.removeIndex(int index)` - Removes the element at `index`, preserving the order of the other elements by shifting all the elements after `index` one slot to the left.
* `void array.removeValue(type value)` - Removed the *first* occurrence of `value` from the array, preserving order like `removeIndex`. Not valid for classes.
* `void array.clear()` - Empties out the array, leaving it with a size of 0.

## Classes

An example of a class definition:

```c++
class ExampleClass {
  // Variables declared in the class are called fields or members.
  int classVar = 999;
  int[] classArray = default;
  bool initialised = false;

  void classMethod() {
    if (initialised == false) {
      initialised = true;
      classArray = new int(0, 0);
    }
    rmEchoInfo("" + classArray.size());
 }
};
// Unlike functions and rules, classes expect a ; after their closing brace.
// This is probably a holdover from C/C++.

void useExampleClass() {
  ExampleClass example;
  example.classMethod(); // outputs 0
  example.classArray.add(5);
  example.classMethod(); // outputs 1
}
```

XS classes do not support constructors, since the fields of the class are always initialized to the default values you specify when you declare the field (this default initialization is sometimes called the default constructor). This can be problematic for arrays, which must have a default value of `default`, but must be initialized to a real array before you use them. So it's generally a good idea to have an `init()` method that the user must call immediately after they instantiate the class, or to use the lazy initialization pattern shown in `classMethod` above.

XS classes are pass by value. Again this can be confusing if you're coming from another language, where they're typically pass by reference. Classes don't support inheritance either, so they're probably more accurately thought of as structs (if you're familiar with the class/struct distinction in some languages).

When passing a class to a function, you don't need to give the arg a default value. The arg is implicitly optional, and will use the default initializer.

```c++
void classByValue(ExampleClass e) {
  e.classVar = 123;
  rmEchoInfo("" + e.classVar);
}

void classByReference(ref ExampleClass f) {
  f.classVar = 456;
  rmEchoInfo("" + f.classVar);
}

void useExampleClass() {
  ExampleClass example;
  rmEchoInfo("" + example.classVar);  // Outputs 999
  classByValue(example);              // Outputs 123
  rmEchoInfo("" + example.classVar);  // Outputs 999 because e is a *copy* of example
  classByReference(example);          // Outputs 456
  rmEchoInfo("" + example.classVar);  // Outputs 456 because f is the *same instance* as example
  classByValue();                     // Outputs 123
}
```

## Arrays of Classes

Arrays of classes generally work like any other array, with a few quirks:

- The array constructor only has one arg, the length, since all the elements will be default initialized: `new ExampleClass(0)`
- `array[index].classMethod();` is not supported (it's a syntax error). You must load the class from the array before accessing its fields and methods: `ExampleClass e = array[index];` then `e.classMethod();`.
- Since classes are pass by value, if you want to modify one of the classes in the array, you must read it, modify it, then write it: `ExampleClass e = array[index];` then `e.classVar = 789;` then `array[index] = e;`.

## Lambdas/Function Pointers

XS allows functions to be used as variables, and allows a limited lambda-like syntax to create anonymous functions:

```c++
int(int, int) add = [](int a=-1, int b=-1) -> int { return a + b; };
```

These can be used as function arguments to do some useful things, for instance a function that applies an arbitrary filter to an array

```c++
int[] ArrayFilter(ref int[] arr, bool(int) filter = [](int val=-1) -> bool { return true; })
{
  int[] output = new int(0, 0);
  for (int i=0; i<arr.size(); i++)
  {
     if (filter(arr[i]))
     {
       output.add(arr[i]);
     }
  } 
  return output;
}
```

A function defined the "conventional" way may be passed to a function expecting a function pointer argument.

Arrays of function pointers are supported and work like arrays of other base types, but the syntax for them can get rather difficult to understand:

```c++
// An array of 10 functions which are initialised to an add function
int(int, int)[] functionArray = new int(int, int)(10, [](int a=-1, int b=-1) -> int { return a + b; });
```

Functions accepting variables by reference are legal:
```c++
int(ref int[]) function = [](ref int[] array) -> int { return array.add(0); };
```

## Rules and Entry Points

All XS runtimes should define a `void main()` which accepts no arguments and should not return a value. In the case of trigger scripting, this is generated by the game itself. For AI and Triggers, this function is run immediately upon the game starting. For Random Map scripting, this function _is_ the entirety of the script and needs to build the entirety of the map.

Triggers and AI can additionally define "rules", which are blocks of code run periodically and can be activated and deactived by other rules. These are defined somewhat differently to regular functions:

```c++
rule ExampleRule
active
minInterval 1
{
    int now = xsGetTime();
}
```

The keywords between the rule body and name affect the behaviour of the rule:

* `active`/`inactive` - whether or not the rule is enabled by default
* `minInterval <int>`, `maxInterval <int>`, `highFrequency` - min/maxIntervals are defined in seconds. It is up to the engine exactly how often the rule is called. It is unclear what the difference between `highFrequency` and `minInterval 0` is, though attempting to use both together is not permitted.
* `runImmediately` - the rule will be run as soon as the game starts.
* `group <group name>` - adds the rule to a group, which can be controlled in its entirety with functions such as `xsEnableRuleGroup`. The group name should _not_ be wrapped with quotation marks.

## Include

Scripts can include other scripts. Variables defined in an included script that are not in a function can only be accessed if they were declared as `extern`. Functions do not have this limitation.

The paths are relative to the base folder of the script type. For instance, the standard AI script contains the include:
```c++
include "core/main.xs";
```

Include guards are used so that a file is only included in the program once, even if there are multiple `include` statements referencing it. Include guards are written like this:

```c++
#if (defined(SOME_UNIQUE_NAME) == false)
#define SOME_UNIQUE_NAME

// File content

#endif
```

This resolves to `Age of Mythology Retold/game/ai/core/main.xs`.

## Preprocessor conditionals

XS supports certain preprocessor conditionals which are evaluated before compilation. These can be used to check against constant variables or create include guards. Notably, they are evaluated before the script is compiled, and can be used to include or exclude any script lines:

```c++
#if (cDifficultyCurrent == cDifficultyEasy)
const int cEnemiesToSpawn = 5;
#elif (cDifficultyCurrent == cDifficultyModerate)
const int cEnemiesToSpawn = 10;
#else
const int cEnemiesToSpawn = 15;
#endif
```

```c++
rule ThisRuleHasADifferentGroupDependingOnDifficulty
#if (cDifficultyCurrent == cDifficultyEasy)
group EasyRuleGroup
#else
group OtherRuleGroup
#endif
```
