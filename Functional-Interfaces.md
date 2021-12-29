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

| Functional Interface | Funtion Type         | Method              |
| -------------------- | -------------------- | ------------------- |
| Predicate            | T -> boolean         |  boolean test(T t)  |
| Function             | T -> R               | R apply(T t)              |
| Supplier	       | Nothing -> T         |	T get()             |
| Consumer 	       | T -> Nothing         |	void accept(T t)    |
| UnaryOperator	       | T -> T	              |                     |
| BinaryOperator       | (T, U) -> R          |	maxBy(Comparator<? super T> comparator), minBy(Comparator<? super T> comparator) |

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