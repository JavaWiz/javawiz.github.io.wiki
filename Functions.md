The most simple and general case of a lambda is a functional interface with a method that receives one value and returns another. This function of a single argument is represented by the Function interface, which is parameterized by the types of its argument and a return value:
```
public interface Function<T, R> { … }
```
One of the usages of the Function type in the standard library is the `Map.computeIfAbsent` method. This method returns a value from a map by key, but calculates a value if a key is not already present in a map. To calculate a value, it uses the passed Function implementation:
```
Map<String, Integer> nameMap = new HashMap<>();
Integer value = nameMap.computeIfAbsent("John", s -> s.length());
```
In this case, we will calculate a value by applying a function to a key, put inside a map, and also returned from a method call. **We may replace the lambda with a method reference that matches passed and returned value types.**

Remember that an object we invoke the method on is, in fact, the implicit first argument of a method. This allows us to cast an instance method length reference to a Function interface:
```
Integer value = nameMap.computeIfAbsent("John", String::length);
```
The Function interface also has a default compose method that allows us to combine several functions into one and execute them sequentially:
```
Function<Integer, String> intToString = Object::toString;
Function<String, String> quote = s -> "'" + s + "'";

Function<Integer, String> quoteIntToString = quote.compose(intToString);

assertEquals("'5'", quoteIntToString.apply(5));
```
### Primitive Function Specializations
Since a primitive type can’t be a generic type argument, there are versions of the Function interface for the most used primitive types double, int, long, and their combinations in argument and return types:
* IntFunction, LongFunction, DoubleFunction: arguments are of specified type, return type is parameterized
* ToIntFunction, ToLongFunction, ToDoubleFunction: return type is of specified type, arguments are parameterized
* DoubleToIntFunction, DoubleToLongFunction, IntToDoubleFunction, IntToLongFunction, LongToIntFunction, LongToDoubleFunction: having both argument and return type defined as primitive types, as specified by their names

As an example, there is no out-of-the-box functional interface for a function that takes a short and returns a byte, but nothing stops us from writing our own:
```
@FunctionalInterface
public interface ShortToByteFunction {

    byte applyAsByte(short s);

}
```
Now we can write a method that transforms an array of short to an array of byte using a rule defined by a ShortToByteFunction:
```
public byte[] transformArray(short[] array, ShortToByteFunction function) {
    byte[] transformedArray = new byte[array.length];
    for (int i = 0; i < array.length; i++) {
        transformedArray[i] = function.applyAsByte(array[i]);
    }
    return transformedArray;
}
```
Here’s how we could use it to transform an array of shorts to an array of bytes multiplied by 2:
```
short[] array = {(short) 1, (short) 2, (short) 3};
byte[] transformedArray = transformArray(array, s -> (byte) (s * 2));

byte[] expectedArray = {(byte) 2, (byte) 4, (byte) 6};
assertArrayEquals(expectedArray, transformedArray);
```
### Two-Arity Function Specializations
To define lambdas with two arguments, we have to use additional interfaces that contain “Bi” keyword in their names: `BiFunction`, `ToDoubleBiFunction`, `ToIntBiFunction`, and `ToLongBiFunction`.

`BiFunction` has both arguments and a return type generified, while `ToDoubleBiFunction` and others allow us to return a primitive value.

One of the typical examples of using this interface in the standard API is in the Map.replaceAll method, which allows replacing all values in a map with some computed value.

Let's use a BiFunction implementation that receives a key and an old value to calculate a new value for the salary and return it.
```
Map<String, Integer> salaries = new HashMap<>();
salaries.put("John", 40000);
salaries.put("Freddy", 30000);
salaries.put("Samuel", 50000);

salaries.replaceAll((name, oldValue) -> 
  name.equals("Freddy") ? oldValue : oldValue + 10000);
```
### Don't Overuse Default Methods in Functional Interfaces
We can easily add default methods to the functional interface. This is acceptable to the functional interface contract as long as there is only one abstract method declaration:
```
@FunctionalInterface
public interface Foo {
    String method(String string);
    default void defaultMethod() {}
}
```
Functional interfaces can be extended by other functional interfaces if their abstract methods have the same signature:
```
@FunctionalInterface
public interface FooExtended extends Baz, Bar {}
	
@FunctionalInterface
public interface Baz {	
    String method(String string);	
    default String defaultBaz() {}		
}
	
@FunctionalInterface
public interface Bar {	
    String method(String string);	
    default String defaultBar() {}	
}
```
Just as with regular interfaces, extending different functional interfaces with the same default method can be problematic.

For example, let's add the defaultCommon() method to the Bar and Baz interfaces:
```
@FunctionalInterface
public interface Baz {
    String method(String string);
    default String defaultBaz() {}
    default String defaultCommon(){}
}

@FunctionalInterface
public interface Bar {
    String method(String string);
    default String defaultBar() {}
    default String defaultCommon() {}
}
```
In this case, we'll get a compile-time error:
```
interface FooExtended inherits unrelated defaults for defaultCommon() from types Baz and Bar...
```
To fix this, the defaultCommon() method should be overridden in the FooExtended interface. We can provide a custom implementation of this method; however, we can also reuse the implementation from the parent interface:
```
@FunctionalInterface
public interface FooExtended extends Baz, Bar {
    @Override
    default String defaultCommon() {
        return Bar.super.defaultCommon();
    }
}
```
It's important to note that we have to be careful. Adding too many default methods to the interface is not a very good architectural decision. This should be considered a compromise, only to be used when required for upgrading existing interfaces without breaking backward compatibility.

### Instantiate Functional Interfaces With Lambda Expressions
The compiler will allow us to use an inner class to instantiate a functional interface; however, this can lead to very verbose code. We should prefer to use lambda expressions:
```
Foo foo = parameter -> parameter + " from Foo";
```
Over an inner class:
```
Foo fooByIC = new Foo() {
    @Override
    public String method(String string) {
        return string + " from Foo";
    }
};
```
The lambda expression approach can be used for any suitable interface from old libraries. It is usable for interfaces like `Runnable`, `Comparator`, and so on; however, this doesn't mean that we should review our whole older code base and change everything.

### Avoid Overloading Methods With Functional Interfaces as Parameters

We should use methods with different names to avoid collisions:
```
public interface Processor {
    String process(Callable<String> c) throws Exception;
    String process(Supplier<String> s);
}

public class ProcessorImpl implements Processor {
    @Override
    public String process(Callable<String> c) throws Exception {
        // implementation details
    }

    @Override
    public String process(Supplier<String> s) {
        // implementation details
    }
}
```
At first glance, this seems reasonable, but any attempt to execute either of the ProcessorImpl‘s methods:
```
String result = processor.process(() -> "abc");
```
Ends with an error with the following message:
```
Exception in thread "main" java.lang.Error: Unresolved compilation problem: 
	The method process(Callable<String>) is ambiguous for the type Processor
```
To solve this problem, we have two options. The first option is to use methods with different names:
```
String processWithCallable(Callable<String> c) throws Exception;

String processWithSupplier(Supplier<String> s);
```
The second option is to perform casting manually, which is not preferred:
```
String result = processor.process((Supplier<String>) () -> "abc");
```
### Use “Effectively Final” Variables
Accessing a non-final variable inside lambda expressions will cause a compile-time error, but that doesn’t mean that we should mark every target variable as final.

According to the “effectively final” concept, a compiler treats every variable as final as long as it is assigned only once.

It's safe to use such variables inside lambdas because the compiler will control their state and trigger a compile-time error immediately after any attempt to change them.

For example, the following code will not compile:
````
public void method() {
    String localVariable = "Local";
    Foo foo = parameter -> {
        String localVariable = parameter;
        return localVariable;
    };
}
```
The compiler will inform us that:

Variable 'localVariable' is already defined in the scope.
This approach should simplify the process of making lambda execution thread-safe.

### Protect Object Variables From Mutation
One of the main purposes of lambdas is use in parallel computing, which means that they're really helpful when it comes to thread-safety.

The “effectively final” paradigm helps a lot here, but not in every case. Lambdas can't change a value of an object from enclosing scope. But in the case of mutable object variables, a state could be changed inside lambda expressions.

Consider the following code:
```
int[] total = new int[1];
Runnable r = () -> total[0]++;
r.run();
```
This code is legal, as total variable remains “effectively final,” but will the object it references have the same state after execution of the lambda? No!

Keep this example as a reminder to avoid code that can cause unexpected mutations.