## Value Loading and Returning:

Currently the compiler can generate opcodes for simple functions. For example, the following simple function:

```
fn returns_boolean {
  val is_true = true
  return is_true
}

fn simple_function {
  val number = 5
  val string = "string"
  val a_boolean = returns_boolean()

  return number
}
```

Generates the following byte code lit images. For `returns_boolean` we have:

```
(0x90) LdTrue: 	[variable] 	00 
(0xc8) RetV: 	[varnum] 	00 
(0xff) EndFunc: 

Image: returns_boolean (9 bytes)
01 00 00 00 90 00 c8 00 ff 
```

And for `simple_function`, we have:

```
(0xd3) LdUi64: 	[varnum] 	00 	[value] 	05 
(0xd1) LdStr: 	[varnum] 	01 	[text: string] 	[string-index: 2]
(0x44) CallRt: 	[function-name: returns_boolean] 	[fqn: 0]	[store-location] 	02 
(0xc8) RetV: 	[varnum] 	00 
(0xff) EndFunc: 

Image: simple_function (30 bytes)
03 00 00 00 d3 00 05 00 00 
00 00 00 00 00 d1 01 02 00 00 
00 44 01 01 00 00 00 02 c8 00 
ff  
```

### Virtual Variable Registers:

Here, `[varnum]` corresponds to which virtual register to load the value into. So:
```
(0xd3) LdUi64: 	[varnum] 	00 	[value] 	05 
```

means emit the opcode `0xd3` (`LdUi64`) to load the constant `5` into virtual variable `0`. The following statement:

```
(0xc8) RetV: 	[varnum] 	00 
```

Performs a return with the value of virtual register `00`.

### Method calls:

Near the end of `simple_function` we see an example of a function call with a return value:

```
(0x44) CallRt:  [function-name: returns_boolean]    
                [fqn: 0]    [store-location]    02 
```

Here `CallRt (0x44)` performs a call and stores the return value in the virtual register indicated by `[store-location]`. Notice that the plain string name of the function being called is `returns_boolean`, however, it's fully-qualified name (fqn) is `0`. The way this works is all strings are stored in a string table, and then referenced using string index numbers. 

Since `returns_boolean` is the first string entry in the program, it's fqn is `0`, and `simple_function` is fqn `1`. However, what about something like this:

```
fn first {
  fn second {

  }
}
```

The fqn for `first` would be `0`, but the fqn for `second` would be `0.1`, because although the string `second` by itself has a string index of `1`, it is nested within the `first` namespace, thus its location is `0.1`, and not simply `1`.


## Class Contructors:

The verba compiler can also currently parse and build constructor functions:

```
class MyClass {
  public MyClass() {
    val implicit_cast : object = "something"
    print(implicit_cast)
  }
}
```

The emitted opcodes for this function are:

```
(0xd1) LdStr: 	[varnum] 	00 	[text: something] 	[string-index: 1]
(0x43) Call: 	[function-name: print] 	[fqn: 0]
(0xc7) Ret: 
(0xff) EndFunc: 

Image: MyClass (18 bytes)
02 00 00 00 d1 00 01 00 00 
00 43 01 00 00 00 00 c7 ff 
```

You'll note here that the compiler was able to infer that the result of `print` should not be captured, and so it emitted a `Call` opcode, rather than the `CallRet` opcode we saw earlier. It does this by walking the expression tree graph to determine what happens with the value after the function returns.