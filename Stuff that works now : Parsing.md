Currently, the parser is able to parse and graph the following expressions:

```
#: Importing namespaces
withns vm.some_namespace

#: Some basic functionality
namesapce a_namespace {

  #[HashTag]
  #[GenericHashtag<String>]
  #[HashtagWithLambda(x -> x)]
  @[SimpleAspect]
  @[named_aspect : SomeAspect]
  @[newed_aspect : new NewedAspect]
  @[injected_aspect : inject NewedAspect]
  fn tagged_up_function { }

  #: Some simple functions:
  fn an_empty_function
  fn paramaterized_function(string_parameter : utf) {
   print(string_parameter)
  }

  #: Some polymorphics
  trait MyTrait
  class SimpleClass
  class DerivedClass : SimpleClass, MyTrait
  class Person(first_name : utf, last_name : utf, age : int)

  class Contructor {
    public Constructor(value : int) {
      print(value)
    }
  }

  #: Object Types
  fn my_function() {
    val type_inferred_literal = 42
    val explicit_type : object = new Object()
    val mut mutable_literal = "welcome"
    val lambda = (lhs, rhs) -> lhs + rhs

    val dependency = inject MyTrait

    val array = [ 1, 2, 3 ]
    #: val djson = { first: "first" }

    #: Async call to empty nested function
    fn nested_function
    val future_value = async nested_function()
    return future_value
  }
}

markup MyMarkup {
  <root>
    <parent>
      <child/>
    </parent>
    <node />
  <root>
}
```