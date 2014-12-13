The following samples come from the file `GraphingTests.v`:

### Type inference:

Since Verba is by default a statically typed language, it's important for it to be able to resolve the types of all functions and objects.

```

#: These test simple literal return value
fn returns_unit
fn returns_utf { return "Should say utf" }
fn returns_int { return 42 }


#: Here 'item' is of type 'MyClass'
public class MyClass
fn returns_type(item : MyClass) { return item }

#: Here, however, parameter is 'dynamic' or 'untyped'
fn returns_dyna(parameter) { return parameter }

#: This returns the value of an item:
fn returns_value {
  val value = 10
  return value
}

#: This returns the value of a type-inferred chain (here: utf)
fn returns_chain {
  val first = "this is what should be returned"
  val second = first
  val third = second

  return third
}
```

Run against the following code:

```
// Sandbox.java
import com.verba.language.build.Build;
import com.verba.language.build.BuildConfiguration;
import com.verba.language.parse.expressions.blockheader.functions.FunctionDeclarationExpression;
import com.verba.language.parse.expressions.categories.NamedExpression;
import com.verba.language.parse.expressions.categories.TypedExpression;

public class Sandbox {
  public static void main(String[] args) throws Exception {
    BuildConfiguration configuration = new BuildConfiguration()
      .isDebugBuild(true)
      .shouldCreateSymbolTable(true)
      .shouldEmitCode(false);

    Build build = Build.fromSingleFile("GraphingTests.v", configuration);
    for (TypedExpression expression : build.allExpressions().ofType(FunctionDeclarationExpression.class)) {
      NamedExpression namedExpression = (NamedExpression)expression;
      String output = String.format("%s \t[returns: %s]",
        ((NamedExpression) expression).name(),
        expression.resolvedType().name());

      System.out.println(output);
    }
  }
}
```

The following outputs the types for each function declaration:

```
// Output:
returns_unit 	[returns: unit]
returns_utf 	[returns: utf]
returns_int 	[returns: int]
returns_type 	[returns: MyClass]
returns_dyna 	[returns: dynamic]
returns_value 	[returns: int]
returns_chain 	[returns: utf]
```

Notice that functions that have no declared type return `unit` rather than `void`. This makes functional programming concepts such as mapping, as well as asynchronous programming much easier.

### Polymorphism

```
# Polymorphism tests
class NonBase {
  val not_a_member : utf
}

class Base {
  val base_class_member = 1
}

trait BaseTrait {
  fn base_trait_function() { }
}

class Derived : Base, BaseTrait {
  fn local_function
  val local_member : utf
}
```

Run against the following code:

```
// Sandbox.java
package com.verba.scratchpad;

import com.verba.language.build.Build;
import com.verba.language.build.BuildConfiguration;
import com.verba.language.graph.symbols.table.entries.Symbol;
import com.verba.language.parse.expressions.blockheader.classes.PolymorphicDeclarationExpression;

/**
 * Created by sircodesalot on 14-2-16.
 */
public class Sandbox {
  public static void main(String[] args) throws Exception {
    BuildConfiguration configuration = new BuildConfiguration()
      .isDebugBuild(true)
      .shouldCreateSymbolTable(true)
      .shouldEmitCode(false);

    Build build = Build.fromSingleFile("GraphingTests.v", configuration);
    PolymorphicDeclarationExpression derivedClass = build.symbolTable()
      .findSymbolForType("Derived")
      .expressionAs(PolymorphicDeclarationExpression.class);

    System.out.println("Is this derived from Base? " + derivedClass.isDerivedFrom("Base"));
    System.out.println("Is this derived from BaseTrait? " + derivedClass.isDerivedFrom("BaseTrait"));
    System.out.println("Is this derived from NonTrait? " + derivedClass.isDerivedFrom("NonTrait"));
    System.out.println();

    for (Symbol expression : derivedClass.allMembers()) {
      System.out.println("Derived class has member: " + expression.fqn() + " of type " +
        expression.expression().getClass().getSimpleName());
    }
  }
}
```

This code generates the following output:

```
// Output:
Is this derived from Base? true
Is this derived from BaseTrait? true
Is this derived from NonTrait? false

Derived class has member: Derived.local_function of type FunctionDeclarationExpression
Derived class has member: Derived.local_member of type ValDeclarationStatement
Derived class has member: Base.base_class_member of type ValDeclarationStatement
Derived class has member: BaseTrait.base_trait_function of type FunctionDeclarationExpression
```