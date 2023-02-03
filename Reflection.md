Aide Reflection contains set of classes to simplify your work with reflection.

# LambdaWrapperHolder

`LambdaWrapperHolder` allows you to wrap reflected methods into lambda expressions dynamically using `LambdaMetaFactory`. Such wrapped methods can be called as fast as direct invocation unlike standard reflective call.

## Invokers

Invokers are wrapper functions in which your methods will be wrapped. There are 2 types of invokers exist:

### Invoker
Methods annotated as `@Invoker` can be used as 'generic` methods. It means they are not tied to specific signature, so one invoker can wrapped many functions. Only return type (void or not) and arguments count matter. Parameter types and return type (if it is not void) should be `Object` to return any type and accept any types of arguments.

### ExactInvoker
Unlike `@Invoker` functions annotated as `@ExactInvoker` are strictly binded to their signatures. So they can only wrap methods with same signature. It means everything matter: return type (must be exactly the same, unlike `@Invoker`), parameter types and their count.

### Create invokers
Invokers creation is simple:
1) Create interface. Invokers can be created ONLY from interfaces
2) Define methods in new interface
3) Annotate them with `@Invoker` or `@ExactInvoker`
4) Load methods or full interface to `LambdaWrapperHolder`

IMPORTANT: If you want to wrap non-static method or constructor of inner class, your invoker must have at least one argument in which caller object will be passed. So if your method takes 1 argument then invoker needs 2 arguments: 1 for caller and 1 for actual parameter

#### Example
```java
public interface TestInterface {
    // Can wrap only functions which return String and takes only one argument of type int
    @ExactInvoker
    String exact(Object caller, int id);

    // Can wrap any function which return anything and takes no arguments
    @Invoker
    Object call(Object caller)
}
```

Now load methods or full interface:
```java
// Create holder with default LambdaWrapper initialization
LambdaWrapperHolder lambdaWrapperHolder = LambdaWrapperHolder.DEFAULT;
// Load all annotated methods from TestInterface
lambdaWrapperHolder.add(TestInterface.class);
// Or load methods directly
Method testMethod = ReflectionUtil.getMethod(TestInterface.class, "exact", Object.class, int.class);
lambdaWrapperHolder.add(testMethod);
```

## Wrapping
There are 3 types of wrapping:

### wrap

### wrapExact

### wrapSafe

# ReflectionUtil

# AnnotationProcessor