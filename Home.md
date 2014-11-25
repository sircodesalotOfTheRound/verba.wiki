Welcome to the Verba wiki!

[Type System](https://github.com/sircodesalotOfTheRound/Verba/wiki/Type-System/)

Creating Classes:

```
# parameterless inline format
class Base
class Derived : Base

# parameterized inline format
class Person(public first_name : utf, public last_name : utf)
class Teacher(public grade_level : int32) : Person
```