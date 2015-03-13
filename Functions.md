Functions are defined with the keyword `fn`. All functions are statically typed, meaning that if no return type is specified, then it will be inferred from the return values.

```
// Explicitly returns int32
fn returns_an_explicit_int32 : int32 {
  val an_int_32 = 10
  return an_int_32
}

// Return value inferred (but still statically typed as int64)
fn returns_an_int64 {
  val int_64 = 42
  return int_64
}

// No return value? Returns 'unit'.
fn returns_unit { }
```

Functions can also be nested within other functions:

```
fn outer_function {
  fn inner_function { }
}
```

Functions can also be made generic using the diamond operator(`< ... >`):

```
fn cast_to_t<T>(thing : object) {
  return thing :> T
}
```