```
@FunctionalInterface
public interface UnaryOperator<T>
extends Function<T,T>
```
`UnaryOperator` interfaces are special cases of a function that receive and return the same value type. This is a specialization of Function for the case where the operand and result are of the same type. The `UnaryOperator` interface receives a single argument. 

This is a functional interface whose functional method is Function.apply(Object).

One of its use cases in the Collections API is to replace all values in a list with some computed values of the same type:
```
List<String> names = Arrays.asList("bob", "josh", "megan");
names.replaceAll(name -> name.toUpperCase());
```
The List.replaceAll function returns void as it replaces the values in place. To fit the purpose, the lambda used to transform the values of a list has to return the same result type as it receives. This is why the UnaryOperator is useful here.

Of course, instead of name -> name.toUpperCase(), we can simply use a method reference:
```
names.replaceAll(String::toUpperCase);
```
One of the most interesting use cases of a BinaryOperator is a reduction operation. Suppose we want to aggregate a collection of integers in a sum of all values. With Stream API, we could do this using a collector, but a more generic way to do it would be to use the reduce method:
```
List<Integer> values = Arrays.asList(3, 5, 8, 9, 12);

int sum = values.stream()
  .reduce(0, (i1, i2) -> i1 + i2);
```
The reduce method receives an initial accumulator value and a `BinaryOperator` function. The arguments of this function are a pair of values of the same type; the function itself also contains a logic for joining them in a single value of the same type. The passed function must be associative, which means that the order of value aggregation does not matter, i.e. the following condition should hold:
```
op.apply(a, op.apply(b, c)) == op.apply(op.apply(a, b), c)
```
The associative property of a `BinaryOperator` operator function allows us to easily parallelize the reduction process.

Of course, there are also specializations of `UnaryOperator` and `BinaryOperator` that can be used with primitive values, namely `DoubleUnaryOperator`, `IntUnaryOperator`, `LongUnaryOperator`, `DoubleBinaryOperator`, `IntBinaryOperator`, and `LongBinaryOperator`.