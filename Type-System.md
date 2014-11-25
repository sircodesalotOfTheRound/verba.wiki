A function with explicitly typed names is invoked statically:

```
# Both 'lhs' and 'rhs' are statically interpreted as 'integers'.
fn add(lhs : int, rhs : int) {
   return lhs + rhs
}
```

When types are omitted, the arguments are dynamically typed.

```
fn dynamically_typed_function(argument) {
   # This will evaluate 'do_something' at runtime.
   argument.do_something()
}
```