## Lambdas in Java 8
Java 8 brought a powerful new syntactic improvement in the form of lambda expressions. A lambda is an anonymous function that we can handle as a first-class language citizen. For instance, we can pass it to or return it from a method.

Before Java 8, we would usually create a class for every case where we needed to encapsulate a single piece of functionality. This implied a lot of unnecessary boilerplate code to define something that served as a primitive function representation.

## Functional interface
Functional interfaces are interfaces that contain exactly one abstract method. These interfaces are also called Single Abstract Method Interface (SAM Interface) and its implementation may be treated as lambda expressions.

It's recommended that all functional interfaces have an informative `@FunctionalInterface` annotation. This clearly communicates the purpose of the interface, and also allows a compiler to generate an error if the annotated interface does not satisfy the conditions. This annotation is not necessary but is highly recommended while creating Functional Interfaces.

Note that Java 8's default methods are not abstract and do not count; a functional interface may still have multiple default methods.

Pre-existing Functional Interfaces (Before Java 8):

Before talking about the newly introduced Functional Interfaces, let’s take a look at some pre-existing ones.

Here, we might be thinking, how come there exist functional interfaces before, when the term itself was introduced in java 8?

The answer is simple, it is just a notion officially added in java 8. What I mean is, this is just a term used for Interfaces with exactly one abstract method. It is normal to find some interfaces like that i.e. with exactly one abstract method even before Java 8.

So, the pre-existing ones are:
* Runnable
* Callable
* ActionListener
* Comparable
* Comparator

Out of all these Functional Interfaces, just one of them is a pure Functional Interface, and that is `Comparator`.

Now pure Functional Interfaces are Interfaces which are intended to be implemented by stateless objects.

To explain this, let’s understand Comparable and stateless objects first.

Stateless objects are objects of a class without instance fields (instance variables). The class may have fields but are compile-time constant (static final).

Comparable is required to be implemented in a class that allows its object to compare itself with other objects of the same class and hence requires a state.

Comparator, on the other hand, is implemented on stateless objects.

Comparators can be implemented using anonymous class
```
Comparator<Employee> byFirstName = new Comparator<Employee>() {
   @Override
   public int compare(Employee e1, Employee e2) {
      return e1.getFirstName().compareTo(e2.getFirstName());
   }
};
```
Or, by using lambda:
```
Comparator<Employee> byFirstName = (e1, e2) -> e1.getName().compareTo(e2.getName());
```
### Functional Interfaces added in Java 8
Java 8 introduced many functional interfaces in Java 8 as a part of the java.util.function package which contains over 43 Functional Interfaces.

All of these are a part of 6 main families which are:
==============================================================
Functional Interface Name	Funtion Type		Method
==============================================================
Predicate					T -> boolean        boolean test(T t)
--------------------------------------------------------------
Function					T -> R				R apply(T t)
--------------------------------------------------------------
Supplier					Nothing -> T		T get()
--------------------------------------------------------------
Consumer 					T -> Nothing		void accept(T t)
--------------------------------------------------------------
UnaryOperator				T -> T				
--------------------------------------------------------------
BinaryOperator				(T, U) -> R			maxBy(Comparator<? super T> comparator), minBy(Comparator<? super T> comparator)
--------------------------------------------------------------

### Functions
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
