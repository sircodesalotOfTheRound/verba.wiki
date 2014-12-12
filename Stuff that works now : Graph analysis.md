# Type inference:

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
import com.verba.language.build.Build;
import com.verba.language.build.BuildConfiguration;
import com.verba.language.parse.expressions.blockheader.functions.FunctionDeclarationExpression;
import com.verba.language.parse.expressions.categories.NamedExpression;
import com.verba.language.parse.expressions.categories.TypedExpression;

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
    for (TypedExpression expression : build.allExpressions().ofType(FunctionDeclarationExpression.class)) {
      NamedExpression namedExpression = (NamedExpression)expression;
      String output = String.format("%s \t[returns: %s]",
        ((NamedExpression) expression).name(),
        expression.resolvedType().name());

      System.out.println(output);
    }

  }
}

returns_unit 	[returns: unit]
returns_utf 	[returns: utf]
returns_int 	[returns: int]
returns_type 	[returns: MyClass]
returns_dyna 	[returns: dynamic]
returns_value 	[returns: int]
returns_chain 	[returns: utf]
```