What about now writing a function that takes a list of `str`ings and returns the `str`ing representation of the list? 

```java
// Define a function that converts a list of integers to a string
fn list_to_str(l: [int]): str {
  return switch l {
    case [] => "[]"
    case [x] => "[" + x + "]"
    case [x, ..xs] => "[" + x + ", " + list_to_str(xs) + "]"
  }
}
```

Isn't it cool? But what about writing a function that takes a `user` type and returns a `str`ing representation of it? 

```java
// Define `user` data type
type user { user(str, int) } // str stands for the name and int for the age

// Define a function that converts a user to a string
fn user_to_str(u: user): str {
  return switch u {
    case user(name, age) => name + " is " + age + " years old"
  }
}
```

We could achieve the same result for any type we got. But, that would be more interesting to write more generic code, wouldn't it? Why not take advantage of the generic types we have seen before in addition to anonymous functions? 

```java
// Define a function that converts a generic list to a string
fn list_to_str<A>(l: [A], show: fn(A): str): str {
  return switch l {
    case [] => "[]"
    case [x] => "[" + f(x) + "]"
    case [x, ..xs] => "[" + show(x) + ", " + list_to_str(xs, f) + "]"
  }
}
```

And now, we can use this function to convert a list of integers to a string. 

```java
// Define a list of integers
my_list: [int] = [1, 2, 3, 4, 5]

// We assume that there exists a function `int_to_str` that converts an integer to a string: int_to_str(x: int): str
result = list_to_str(my_list, int_to_str)
println(result)
```

However, the issue with such a method is that we need to define a function with a different name for each type we want to convert to a string while we could have a single function that calls the appropriate function according to the type.

That's what the extension system is for. It allows you to define overloaded behavior for a function according to the type of the arguments. 

```java
// Define a function that converts a generic list to a string
extend<A> (list: [A]) {
  to_str(show: fn(A): str): str {
    return switch list {
      case [] => "[]"
      case [x] => "[" + show(x) + "]"
      case [x, ..xs] => "[" + show(x) + ", " + xs.to_str(show) + "]"
    }
  }
}
```

Here we have defined a new extension for the `list` type that adds a `to_str` method to it. This method takes a function `show` that converts an element of the list to a string and returns the string representation of the list.

We can extend also the `user` type to add a `to_str` method to it. 

```java
extend (u: user) {
  to_str(): str => switch u {
    case user(name, age) => name + " is " + age + " years old"
  }
}
```

Now we could use the `to_str` method on `my_list` to convert it to a string.  

```java
// Define a list of users
my_list = [user("Alice", 25), user("Bob", 30), user("Charlie", 35)]
result = my_list.to_str(to_str) // to_str is passed as an anonymous function
println(result)
```

And that would compile and print the string representation of the list of users.

The extension system is the mechanism that allows you to define functions with the same name on different types without any name collision. But it has some limitations due to its design:
* You cannot constrain the type of argument of the function you are extending: that means that you can't implicitly pass a `to_str` function to the `to_str` method of a list.
* You can't define an extension on a completely generic type like `A` because there are no generic ways to constrain the type to some extensions.

These limitations are because the extension system is not a full-fledged type class system:
* It doesn't allow you to define a generic interface that can be implemented by different types.
* It lets you define functions with different signatures for each type: extension methods are not isomorphic between types.
