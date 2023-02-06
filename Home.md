Welcome to the aide wiki!

Aide is a set of useful utils for fast reflection, extended optionals and conditionals. It can help you with development of some service or your own framework.

## Reflection

Aide reflection contains utils for reflection such as fast method invocation with lambda wrapping, annotation processing and other useful methods.

Reflective method calls with Aide are simple:

```java
// Get LambdaWrapperHolder isntance with default LambdaWrapper interface loaded
LambdaWrapperHolder lambdaWrapperHolder = LambdaWrapperHolder.DEFAULT;
// Find static method
Method staticMethod = ReflectionUtil.getMethod(TestClass.class, "staticMethod", String.class);
// Wrap static method
// LambdaWrapper - default wrapper interface from Aide
// Void - caller class, in case of static method we don't need caller, so Void
// Integer - return type
MethodHolder<LambdaWrapper, Void, Integer> staticHolder = lambdaWrapperHolder.wrapSafe(staticMethod);
// Invoke static method without caller
int staticResult = staticHolder.invokeStatic("Hello");
```

## Optional

Aide optional contains extended optional classes for String, Boolean types, IfTrue and When conditionals, Object utils.

Extended optionals provides new methods for some types:

```java
BooleanOptional.of(Modifier.isPublic(executable.getModifiers()))
        .ifFalseThrow(() -> ReflectionException.format("Wrapping is supported for PUBLIC methods only!"));
```

With conditionals you can make your code more functional. Thats how Aide reflection uses them:

```java
AbstractSignature signature = IfTrueConditional.create()
        .ifTrue(exact).then(() -> ExactMethodSignature.from(method))
        .orElseGet(() -> MethodSignature.from(method));
```

Or WhenConditional:

```java
WhenConditional.create()
    .when(someObj, Objects::nonNull).then(MyClass::nonNull)
    .when(someObj, Objects::isNull).then(MyClass::isNull)
    .orDoNothing();
```
