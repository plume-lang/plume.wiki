You just discovered one of the real strengths of Plume with type extensions, let's uncover some cool features that come with this system.
Dot-chained calls are a way to chain calls on a type. This is a common pattern in many languages, and it's a way to make your code more readable and concise. In Plume, they're syntactic sugar for a series of function calls.

### Translation of dot calls

In Plume, dot calls are a general feature, not only reserved to type extensions, meaning that you can write such a code:

```java
// Define a function that computes the length of a string
fn add_one(x: int) => x + 1

test = 41.add_one()

@println(test) // 42
```

In this example, we have defined a function `add_one` that takes an integer and returns the integer incremented by one. We then call this function on the integer `41` using the dot notation.

Instead of writing `add_one(41)`, we wrote `41.add_one()`. More generally, for every function `f` that takes a type `A` as an argument, you can call `f` on a value of type `A` using the dot notation:

```java
// Assume we have a function `f` that shapes like this: 
// fn f(x: A, ..args: B): C
result = x.f(1, 2, 3)
// is equivalent to
result = f(x, 1, 2, 3)
```

### Dot-chained calls

Dot-chained calls consist of calling a series of functions on a value. This is like a reducing operation where the result of the previous call is passed as an argument to the next call. 

```java
// Define a function that computes the length of a string and adds one
fn length_plus_one(s: str): int => s.size().add_one()

test: int = "Hello, world!".length_plus_one().show()

println(test) // 14
```

In this example, we applied the `length_plus_one` function on the string `"Hello, world!"` and then called the `show` function on the result. The `show` function converts the integer to a string.

#### Generic dot-chained calls translation

Generally speaking, dot-chained calls are treated in the same way as previous dot calls. But instead of applying a function to a variable or literal, we apply it to the result of the previous call.

```java
// Assume we have a function `f` that shapes like this:
// fn f(x: A, ..args: B): C
// And assume we have a function `g` that shapes like this:
// fn g(x: C, ..args: D): E

result = x.f(1, 2, 3).g(4, 5, 6)
// is equivalent to
result = g(f(x, 1, 2, 3), 4, 5, 6)
```

### Conclusion

Plume is a syntax-tolerant language, meaning that you can write your code in different ways, and building code using some features is not a fatality. 

Dot-chained calls may be used in specific cases to improve readability and conciseness. But in some cases, this is preferable just to split your calls into variable declarations without meaningful names.