As opposed to the Supplier, the Consumer accepts a generified argument and returns nothing. It is a function that is representing side effects.

For instance, let’s greet everybody in a list of names by printing the greeting in the console. The lambda passed to the List.forEach method implements the Consumer functional interface:
```
List<String> names = Arrays.asList("John", "Freddy", "Samuel");
names.forEach(name -> System.out.println("Hello, " + name));
```
There are also specialized versions of the Consumer — `DoubleConsumer`, `IntConsumer` and `LongConsumer` — that receive primitive values as arguments. One of its use cases is iterating through the entries of a map:
```
Map<String, Integer> ages = new HashMap<>();
ages.put("John", 25);
ages.put("Freddy", 24);
ages.put("Samuel", 30);
ages.forEach((name, age) -> System.out.println(name + " is " + age + " years old"));
```
Another set of specialized `BiConsumer` versions is comprised of `ObjDoubleConsumer`, `ObjIntConsumer`, and `ObjLongConsumer`, which receive two arguments; one of the arguments is generified, and the other is a primitive type.