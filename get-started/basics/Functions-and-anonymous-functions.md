After having learned about variables and basic types, we want to create more complex programs that especially interact with user-defined variables. This is where functions come into play. Functions are a way to define a block of code that can be executed multiple times with different arguments. In Plume, functions are first-class citizens, meaning that they can be passed as arguments to other functions, returned from other functions, and assigned to variables. 

### Declaring a function

Like variables, functions are declared without a specific keyword. You can declare a function by writing its name followed by a list of arguments and a block of code or an inline expression. 

```java
// Declare a function named `add` that takes two arguments `a` and `b` and returns their sum
add(a: int, b: int): int => a + b
```

```java
// Declare a function that add twice the value of `a` to the value of `b`
add_twice(a: int, b: int): int => 
  c = add(a, a)
  return add(c, b)
```

#### Return statement

In the previous example, `return` has been used in one case and not in the other. This is because the `return` statement depends on the context of the function. If the function is a block of code, you need to use the `return` statement to return a value. If the function is an inline expression, you may omit it.

### Anonymous functions

Anonymous functions are functions that are declared without a name. They are useful when you need to pass a function as an argument to another function or when you need to return a function from another function. 

```java
// Declare a function that apply a function to a value
apply<A, B>(f: (A) -> B, value: A): B => f(value)

// Use the `apply` function to apply an anonymous function to a value
result = apply(x => x + 1, 42) // This will return `43`
```

#### Generic types

In the previous example, the `apply` function has been declared with generic types. This is a way to make the function more flexible and to accept any type of value. The `A` and `B` types are placeholders that will be replaced by the actual types when the function is called.

Generics permit to writing of more generalized code and to avoid code duplication. 

#### Function types

As said before, functions are first-class citizens in Plume. This means that they may be better typed than a simple `int` or `str`. In Plume, you can define a function type by writing `(A, B, C, ...) -> R` where `A`, `B`, `C`, ... are the types of the arguments and `R` is the type of the return value. 

So `add`'s type would be `(int, int) -> int`, and `apply`'s type would be `((A) -> B, A) -> B`.
