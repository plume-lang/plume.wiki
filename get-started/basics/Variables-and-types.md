Variables are the most user-defined basic features that you can manipulate in the language. They're used to store values of different types and to manipulate them. 

In Plume, what we call variables are immutable by default. That means that once you assign a value to a variable, you can't change it. This is a design choice to ensure that the code is safer and easier to reason about.

Variables are technically referring to a memory location that can be updated. But in Plume, we prefer distinguishing between variables and mutable variables.
A variable is just a value identified by a name.

So a variable is just an identifier that you can use to store a value. In Plume, an identifier can be anything that starts with a letter and can contain letters, numbers, and underscores.

### Declaring a variable

The variable declaration does not make the use of a specific keyword like `var` or `let` in other languages. You can declare a variable by just writing its name and assigning a value to it. 

```java
// Declare a variable named `my_variable` and assign the value `42` to it
my_variable = 42
```

You might also want to specify the type of the variable. In Plume, you can do this by using the colon operator followed by the type of the variable.

```java
// Declare a variable named `my_variable` of type `int` and assign the value `42` to it
my_variable: int = 42
```

If you don't specify the type of the variable, Plume will infer it from the value you assign to it. But when specifying it, it will be checked to ensure that the value you assign to it is of the correct type.

```rs
mut x: str = "Hello, world!" // This is correct
y: str = 42 // This will raise a type error because 42 is an integer and not a string
```

### Mutable variables

You may have noticed that we used the `mut` keyword in the previous example. This keyword is used to declare a mutable variable. A mutable variable is a variable that you can update after its declaration.

```java
// Declare a mutable variable named `my_variable` of type `int` and assign the value `42` to it
mut my_variable: int = 42
```

You can update the value of a mutable variable by using the assignment operator.

```java
// Update the value of the variable `my_variable`
my_variable = 43
```

But, you can't update the value of a mutable variable with a value of a different type.

```java
// This will raise a type error because the value is a string and not an integer
my_variable = "Hello, world!"
```

### Literals

A literal is a fixed value that you directly write in your code. That's an alternative name to primitive values. In Plume, you can use the following literals:
- `int`: an integer value like `42`
- `float`: a floating-point value like `3.14`
- `str`: a string value like `"Hello, world!"`
- `bool`: a boolean value like `true` or `false`
- `char`: a character value like `'a'`

Literals are the most basic values you can use in your program.

### Lists

The language also provides lists to store multiple values. A list is a collection of values that you can access by their index. 

```java
// Declare a list of integers
my_list: [int] = [1, 2, 3, 4, 5]
```

You can access the values of a list by using the index of the value you want to access. The index starts at `0`.

```java
// Access the first value of the list
first_value = my_list[0] // This may be `1` but can be None
```

An important thing to note is that you can't define what we call a heterogeneous list. That means that you can't store different types of values in the same list. 

```java
// This will raise a type error because the list contains both integers and strings
my_list = [1, "Hello, world!"]
```

### Tuples

A tuple is a fixed-size collection of values. It's like a list but with a fixed number of elements and each element can have a different type.

```java
// Declare a tuple of an integer and a string
my_tuple: (int, str) = (42, "Hello, world!")
```

You can access the values of a tuple by using either `fst` or `snd` functions:

```java
// Access the first value of the tuple
first_value = my_tuple.fst() // This will return `42`
second_value = my_tuple.snd() // This will return `"Hello, world!"`
```

> Tuples are a standard library feature in Plume. They are not built-in like lists or literals.

### Unit

The `unit` type is a type that represents nothing. It's like the `void` in other languages. It's used when you don't need to return a value from a function.

```java
// Declare a variable of type `unit`
my_unit: unit = unit
```

> `()` is an alias for `unit` type.
