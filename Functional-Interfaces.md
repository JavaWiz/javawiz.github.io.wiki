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