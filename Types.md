Classes are used to structure and organize data. Classes are defined using the keyword `class`:

```
class SimpleClass { }
```

## Inline Classes

An Inline Class (classes with a single, public constructor) can be defined using inline parameter notation:

```
class InlineClass(x, y)
class InlineClassWithNoParameters
class InlineClassWithBody(x, y) { }
```

## Traits
Traits are non-instantiable units for mixing into classes:
```
trait Lover {
  public abstract fn love
}

trait Fighter {
  public abstract fn fight
}

class Man : Lover, Fighter {
  public override fn fight { ... }
  public override fn love { ... }
}
```

## Inheritance
Classes can extend one base class, but implement base traits. Inheritance is performed using the `:` operator.
```
trait FirstTrait
trait SecondTrait

abstract class AbstractBaseClass

class ConcreteClass : AbstractBaseClass, FirstTrait, SecondTrait
```

> Note that the base class must be the first item in the list following the `:` operator.

## Anonymous Classes
Anonymous classes are 'nameless'. 

```
fn make_rectangle(length : int, width : utf) {
  return new {
    val length  # The value of length is inferred from the context
    val width   # The value of width is also inferred.
    
    val area = length * width
    val is_square = (length == width)    

    # The value of perimeter is derived by using a private function.
    val perimeter = double(length) + double(width)

    # A private helper function
    private fn double(value : int) {
      return 2 * value;
    } 
  }
}
```

Here, since we're returning the anonymous class, the function return type is also inferred to be this anonymous type. This means that functions calling this function can also infer the type of the inner anonymous class:

```

# ... borrowing 'make_rectangle' from above.
fn main() {
  val the_rectangle = make_rectangle(3, 4)
  print("The rectangle has an area of: ${the_rectangle.area}")
}
```