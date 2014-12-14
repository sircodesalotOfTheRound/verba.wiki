Compilers typically fall into three phases: 

* Parse
* Syntax Tree / Symbol Table
* Outputted Code

Since not all features are currently fully implemented, this page demonstrates the features that are at least implemented at the level of parse. The parser is able to correctly recognize and structure the following expressions (from `ParseOnly.v`):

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
  class InlineClass(first_name : utf, last_name : utf, age : int)

  class MuliContructorClass {
    val member_variable : int
    public Constructor(value : int) {
      member_variable = value
    }

    public Constructor(value : int, string : utf) {
      member_variable = int
      print(string)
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

The above code can be parsed using a parse-only build:

```
// Sandbox.java:

package com.verba.scratchpad;

import com.verba.language.build.Build;
import com.verba.language.build.BuildConfiguration;
import com.verba.language.parse.expressions.VerbaExpression;

public class Sandbox {
  public static void main(String[] args) throws Exception {
    BuildConfiguration configuration = new BuildConfiguration()
      .isDebugBuild(true)
      .shouldCreateSymbolTable(false)
      .shouldEmitCode(false);

    Build build = Build.fromSingleFile("ParseOnly.v", configuration);

    for (VerbaExpression expression : build.allExpressions()) {
      System.out.println(expression);
    }
  }
}
```

Iterating through each `Expression` captured from the build above produces the output:
```

// Output:
com.verba.language.parse.expressions.codepage.VerbaCodePage@238e0d81
com.verba.language.parse.expressions.blockheader.varname.NamedValueExpression@31221be2
com.verba.language.parse.expressions.blockheader.varname.NamedValueExpression@377dca04
com.verba.language.parse.expressions.blockheader.functions.FunctionDeclarationExpression@728938a9
com.verba.language.parse.expressions.blockheader.functions.FunctionDeclarationExpression@21b8d17c
com.verba.language.parse.expressions.blockheader.functions.FunctionDeclarationExpression@6433a2
com.verba.language.parse.expressions.blockheader.varname.NamedValueExpression@5910e440
com.verba.language.parse.expressions.blockheader.varname.NamedValueExpression@6267c3bb
com.verba.language.parse.expressions.blockheader.classes.PolymorphicDeclarationExpression@533ddba
com.verba.language.parse.expressions.blockheader.classes.PolymorphicDeclarationExpression@246b179d
com.verba.language.parse.expressions.blockheader.classes.PolymorphicDeclarationExpression@7a07c5b4
com.verba.language.parse.expressions.blockheader.classes.PolymorphicDeclarationExpression@26a1ab54
com.verba.language.parse.expressions.blockheader.classes.PolymorphicDeclarationExpression@3d646c37
com.verba.language.parse.expressions.statements.declaration.ValDeclarationStatement@41cf53f9
com.verba.language.parse.expressions.blockheader.varname.NamedValueExpression@5a10411
com.verba.language.parse.expressions.blockheader.varname.NamedValueExpression@2ef1e4fa
com.verba.language.parse.expressions.blockheader.varname.NamedValueExpression@306a30c7
com.verba.language.parse.expressions.blockheader.varname.NamedValueExpression@b81eda8
...
```
