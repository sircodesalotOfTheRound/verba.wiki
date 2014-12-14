## Value Loading and Returning:

Currently the compiler can generate opcodes for simple functions. For example, the following simple function:

```
fn simple_function {
  val number = 5
  val string = "string"
  val true_false = true

  return number
}

```

Generates the following byte code lit image:

```
(0xd3) LdUi64: 	[varnum] 	00 	[value] 	05 
(0xd1) LdStr: 	[varnum] 	01 	[text: string] 	[string-index: 1]
(0x90) LdTrue: 	[variable] 	02 
(0xc8) RetV: 	[varnum] 	00 
(0xff) EndFunc: 

Image: simple_function (25 bytes)
02 00 00 00 d3 00 05 00 00 
00 00 00 00 00 d1 01 01 00 00 
00 90 02 c8 00 ff 
```

Here, `[varnum]` corresponds to which virtual register to load the value into. So:
```
(0xd3) LdUi64: 	[varnum] 	00 	[value] 	05 
```

means emit the opcode `0xd3` (`LdUi64`) to load the constant `5` into virtual variable `0`. The following statement:

```
(0xc8) RetV: 	[varnum] 	00 
```

Calls a return with the value of virtual register 00.

## Class Contructors:


```
class MyClass {
  public MyClass() {
    val implicit_cast : object = "something"
    print(implicit_cast)
  }
}
```

```
(0xd1) LdStr: 	[varnum] 	00 	[text: something] 	[string-index: 1]
(0x43) Call: 	[function-name: print] 	[fqn: 0]
(0xc7) Ret: 
(0xff) EndFunc: 

Image: MyClass (18 bytes)
02 00 00 00 d1 00 01 00 00 
00 43 01 00 00 00 00 c7 ff 
```