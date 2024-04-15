Doing more complex tasks on lists especially than just getting elements at specific indexes is a common task in programming. In Plume, this can be done using the slicing operator. This operator enables us to get a subsequence of a list by specifying a range of indexes. 

```java
// Define a list of integers
l: [int] = [1, 2, 3, 4, 5]

// Get the first three elements of the list
first_three = l[..3]
println(first_three) // [1, 2, 3]
```

The slicing operator is the `..` binary operator. It takes two operands: the start index and the end index. The start index is inclusive, and the end index is exclusive. If you omit the start index, it defaults to `0`. If you omit the end index, it defaults to the length of the list. 

```java
// Get the last three elements of the list
last_three = l[2..]
println(last_three) // [3, 4, 5]
```

> Note: the slicing operator is not yet implemented on negative indexes.

### Slicing on other types

The slicing operator is just a syntactic sugar for a function that takes an argument that might be a traversable type and two arguments that represent the start and end indexes. 

This means you can define slicing operations on any type you want. The slicing function is called `slice`:

```java
type test<A> { data([A]) }

extend<A> (t: test<A>) {
  slice(start: int, end: int): test<A> => switch t {
    case data(l) => data(l[start..end])
  }
}

t: test<int> = data([1, 2, 3, 4, 5])

// Get the first three elements of the list

first_three = t[..3]

// Assume that show is implemented for the test type
println(first_three.show(show)) // [1, 2, 3]
```

In this example, we have defined a new extension for the `test` type that adds a `slice` method to it. This method takes two arguments: the start index and the end index, and returns a new `test` type with the sliced list.

### Pattern matching

We can also slice a list pattern. This is useful when we want to match a list against a pattern and extract a subsequence of it. 

```java
fn get_first_three(l: [int]): [int] => switch l {
  case [x, y, z, ..r] => [x, y, z]
  case ? => []
}

l: [int] = [1, 2, 3, 4, 5]

first_three = get_first_three(l)
println(first_three.show(show)) // [1, 2, 3]
```

However, slicing a list pattern is not yet implemented when it's not located at the end of a list pattern. Code such as `[..r, x, ..s]` is not yet supported.
