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
  public abstract love()
}

trait Fighter {
  public abstract fight()
}

class Man : Lover, Fighter
```