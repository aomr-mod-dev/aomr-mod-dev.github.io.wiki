XS is the language used for random map scripts, triggers, and AIs. It's a C-like language, so if you have experience with C, C++, JS, Dart, Java etc it should be pretty familiar to you. In fact it's so similar to C++ that you can use C++ syntax hilighting and even clang-format to auto-format your code.

This guide is targeted at people with some programming experience (any language is fine), who want more detail about XS.

# XS Script Types

The game uses XS for three different things:
1. Triggers (`tr`)
2. Random Maps (`rm`)
3. Computer player AI (`ai`)

All three can access many shared engine functions (notably, those prefixed `kb` and `xs`), but each can also access a specific subset of engine functions, prefixed with the two letters in the list above.

The engine also defines many constants which can be freely used in scripts without needing to be defined. The exact set of these provided for each script type is slightly variable.

# Language

## Types

* `int`: A 32-bit signed integer. That is, a whole number from `-2147483648` to `2147483647`. These values freely over/underflow if exceeded.
* `float`: A 32-bit floating point number. That is, a number that can have a non-integer value, like `1.23`. Think of them like scientific notation numbers (eg 6.21×10⁵), with around 7 decimal places of precision. These can take values between `±340282346638528859811704183484516925440.0`, but cannot represent all integers in this range.
* `bool`: A boolean value. Can only be `true` or `false`. The negate operator `!x` isn't supported, so use `x == false` instead.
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
* Variables are scoped within whatever block they're declared in. That is, you can't access variables outside the `{ ... }` they're created in.
* All variables need an initializer. You can't just write `int x;`.
* Variables aren't allowed to alias other variables. That is, it's an error to declare a variable in an inner scope that has the same name as a variable in the outer scope.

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

### Keywords

As with some other languages, there are various keywords that modify variables' behaviour:

```c++
const int cVariable = 2;
```
Defines a constant variable. In XS, this means its value cannot ever be changed by any means. The engine prefixes all of these with a lowercase `c`.

```c++
extern const int cVariable = 2;
```

Variables defined outside functions prefixed with `extern` can be referenced when included from other files. Functions from other files are accessible without this keyword.

```c++
static int var = 2;
```

This is only valid inside a function or rule body. Variables defined as `static` will retain their value between function calls and rule activations.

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

Functions may call themselves recursively, but exceeding a certain amount of this crashes the game.

The compiler reads a script line-by-line, and will throw an error if a function is not defined before the first attempt to call it. It will not search for a later definition of the function. 

### Keywords

A function declared with the `mutable` keyword can be overwritten by another definition further along in the script source. The later defintion does _not_ also need to use `mutable`. The later definition need not be in the same .xs file. This can be used to create "prototypes" or functions that call each other cyclically. 

## Operators

XS supports the following:

* `+` - also used for string concatenation
* `-`
* `*`
* `/`
* `&&` - logical and
* `||` - logical or
* `%` - modulo
* Logical ternary: `condition ? value if true : value if false`
* `^` - bitwise xor
* `|` - bitwise or
* `&` - bitwise and
* `<<` - bitshift left
* `>>` - bitshift right
<!-- the ! (logical not) seems to work sometimes... but is a bit quirky -->

## References

Most variable types are handled by value:

```c++
int a = 1;
int b = a;
a = 2;
rmEchoInfo("" + b); // Outputs 1, as b copies the value of a, and so changing a afterwards does not affect b
```
<!-- TODO does the above hold for arrays? -->

A function can be made to accept variables by reference, which allows them to modify the passed copy regardless of what they return:
```c++
// When accepting an argument by reference, no default value is needed
void AppendGameTime(ref int[] array)
{
    array.add(xsGetTime());
}
```

## Vectors

Vectors are a collection of 3 `float`s. The components can be referenced using `.x`, `.y` and `.z` respectively.

These are most commonly used as position vectors in the game's 3D space. In Age of Mythology, Y is used as the vertical axis. It can quite frequently be ignored as most objects manage their own height and much of the game's functionality (eg movement and attack range) does not respect the Y axis at all. With the map at default rotation, the bottom corner of the map is the coordinate system origin, heading "northeast" is the X axis, and heading "northwest" is the Z axis.

The engine defines the following constants, which can be useful default values for function arguments:
```c++
const vector cInvalidVector = vector(-1.0, -1.0, -1.0);
const vector cOriginVector = vector(0.0, 0.0 ,0.0);
const vector cXAxisVector= vector(1.0, 0.0, 0.0);
const vector cYAxisVector= vector(0.0, 1.0, 0.0);
const vector cZAxisVector= vector(0.0, 0.0, 1.0);
```

Certain other functions can be accessed with `.` as if they were class methods.
<!-- TODO: which? -->

## Strings

## Floats

<!-- TODO: what exactly causes these? some of them get output as eg "-nan(ind)" - doing undefined operations with eg pow and log may be able to produce these -->

Floats can also take take the special values:
* `inf`
* `-inf`
* `nan`
* `-nan`

These values do not seem to be very useful but can be returned from performing mathematical operations with undefined results.

<!-- TODO it might be useful to note what the largest integer that can be represented exactly is -->

## Arrays

If not contained inside a function or rule body, an array must be defined as:
```c++
type[] var = default;
```
Before it can be used, an array declared this way must be initialised:
```c++
var = new type(arraySize, defaultValue);
```

Inside a function or rule body, the first step can be skipped:
```
void function()
{
   int[] array = new int(10, 0); // an array of 10 ints, all of which are initialised to 0
}
```

Some usage:
```c++
int[] array = new int(10, 0);
// Array items are accessed with []
// XS arrays are zero indexed - the first element is index 0
// As it has 10 elements, the last element is index 9
rmEchoInfo("" + array[0]);

// Append a new number to the end of the array
// This changes the array's size to 11
array.add(50);

// Loop over all items and output them
for (int i=0; i<array.size(); i++)
{
    rmEchoInfo("" + array[i]); // Outputs "0" ten times, then "50"
}
```

Negative indexes or indexes the beyond array's current size (index < 0 or index >= array.size) are illegal and will not return anything useful.

Arrays have the following functions:

* `int array.add(type value)` - Appends `value` to the end of `array`. Increases the array's size by 1. Returns the index at which the element was added.
* `int array.size()` - Returns the size of the array - due to being zero-indexed the highest index is (size-1).
* `void array.resize(int newSize, type initialValue)` - Change the size of an array. If `newSize` is smaller than its current size, values beyond the new end of the array are removed. If `newSize` is larger than its current size, new empty elements are filled with `initialValue`. `initialValue` is not supported for arrays of classes.
* `int array.find(type value)` - Return the index of the first occurence of `value` in the array, or -1 if not found. Not valid for arrays of classes.
* `int array.uniqueAdd(type value)` - Appends `value` to the end of `array` but only if the array did not contain this value already. Returns the index at which the element was added, or the index of the already existing `value` if one was found. Not valid for arrays of classes.
* `void array.insert(int index, type value)`
* `void array.removeIndex(int index)`
* `void array.removeValue(type value)` - Not valid for classes.
* `void array.clear()`


## Classes

An example of a class definition:

```c++

class ExampleClass
{
 int classVar = 1;
 int[] classArray = default;
 bool initialised = false;
 void classMethod()
 {
     if (initialised == false)
     {
         initialised = true;
         classArray = new int(0, 0);
     }
     rmEchoInfo("" + classArray.size());
 }
};
// Unlike functions and rules, classes expect a ; after their closing brace

void UseExampleClass()
{
  ExampleClass example;
  example.classMethod(); // outputs 0
  example.classArray.add(5);
  example.classMethod(); // outputs 1
}

```

XS classes do not support constructors.

## Arrays of Classes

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

This resolves to `Age of Mythology Retold/game/ai/core/main.xs`.

## Preprocessor conditionals

XS supports certain preprocessor conditionals which are evaluated before compilation. These can be used to check against constant variables or create include guards. Notably, they are evaluated at compile time, and can be used to include or exclude any script lines:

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

Include guards can be made like this:

```c++
#if (defined(SOME_SYMBOL) == false)
#define SOME_SYMBOL
// File content
#endif
```

