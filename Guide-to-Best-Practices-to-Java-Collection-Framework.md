## 1. Choosing right collection/map
Refer this Diagram for choosing a right collection.

![](https://i.stack.imgur.com/EmzXy.gif)

You may refer these questions before choosing right collection/map.

* Do I need the ordering to remain?
* Will I have null key/values? Dups?
* Will it be accessed by multiple threads
* Do I need a key/value pair
* Will I need random access?
* Does it allow accessing elements by index?
* Does it offer fast adding and fast removing elements?
## 2. Code for Interface, not for Implementation
**1. Always use interface type as a reference type.**

For example, use List, Set, Map etc interfaces as a reference type.
```java
// Better
List<String> list = new ArrayList<>(); 

// Avoid
ArrayList<String> list = new ArrayList<>();

// Better
Set<String> set = new HashSet<>();

//Avoid
HashSet<String> employees = new HashSet<>();

// Better
Map<String,String> map = new HashMap<>();

//Avoid
HashMap<String,String> map = new HashMap<>();
```
By declaring a collection using an interface type, the code would be more flexible as you can change the concrete implementation easily when needed, for example:
```java
List<String> list = new LinkedList<>(); 
```
When your code is designed to depend on the List interface, then you can swap among List’s implementations with ease, without modifying the code that uses it.

**2. Always use interface type as a return type**

For example,
```java
public Collection listEmployees() {
    List<Employee> employees = new ArrayList<>();
    // add Employees to the list
    return employees;
}
```
**3. Always use Interface Types as a method argument**
```java
public void foo(Set<Integer> numbers) {
}
```
The flexibility of using interface type for a collection is more visible in case of method’s parameters.

## 3. Use generic type and diamond operator
```java
// Avoid
List<Student> listStudents = new ArrayList<Student>();

// Better
List<Student> listStudents = new ArrayList<>();

// Avoid
Map<Integer, Map<String, Student>> map = new HashMap<Integer, Map<String, Student>>();

//Better
Map<Integer, Map<String, Student>> map = new HashMap<>();
```
## 4. Prefer isEmpty() over size()
Avoid checking the emptiness of a collection like this:
```java
if (listOfEmployees.size() > 0) {
    // dos something if the list is not empty  
}
```
Instead, you should use the isEmpty() method:
```java
if (!listOfEmployees.isEmpty()) {
    // dos something if the list is not empty
}
```
There’s no performance difference between isEmpty() and size(). The reason is for the readability of the code.

## 5. Do not return null in a method that returns a collection
If a method is designed to return a collection, it should not return null in case there’s no element in the collection. Consider the following method:
```java
public List<Student> findStudents(String className) {
    List<Student> listStudents = null;
 
    if (//students are found//) {
        // add students to the lsit
    }
 
    return listStudents;
}
```
Here, the method returns null if no student are found. The key point here is, a null value should not be used to indicate no result. The best practice is, returning an empty collection to indicate no result. The above code can be easily corrected by initializing the collection:
```java
List<Student> listStudents = new ArrayList<>;

or 
Collections.empty();
```
Therefore, always check the logic of the code to avoid returning null instead of an empty collection.

## 6. Do not use the classic for loop
There’s nothing wrong if you write code to iterate a list collection like this:
```java
for (int i = 0; i < listStudents.size(); i++) {
    Student aStudent = listStudents.get(i);
 
    // do something with aStudent
}
```
However, this is considered as the bad practice because using the counter variable I may lead to potential bugs if it is altered somewhere inside the loop. Also, this kind of loop is not object-oriented since every collection has its own iterator. So it’s recommended to use an iterator like the following code:
```java
Iterator<Student> iterator = listStudents.iterator();
 
while (iterator.hasNext()) {
    Student nextStudent = iterator.next();
 
    // do something with next student
}
```
Also, the iterator may throw ConcurrentModificationException if the collection is modified by another thread after the iterator is created, which eliminates potential bugs.

Now, it’s better to use the enhanced for loop like this:
```java
for (Student aStudent : listStudents) {
    // do something with aStudent
}
```
As you can see, the enhanced for loop is more succinct and readable though it uses an iterator behind the scenes.

## 7. Favor using forEach() with Lambda expressions
Since Java 8, every collection now provides the forEach() method that encapsulates the iteration code inside the collection itself (internal iteration), and you just pass a Lambda expression to this method. This make the iteration code even more compact, more flexible and more powerful. Here’s an example:
```java
List<String> fruits = Arrays.asList("Banana", "Lemon", "Orange", "Apple");
 
fruits.forEach(fruit -> System.out.println(fruit));
```
This is equivalent to the following enhanced for loop:
```java
for (String fruit : fruits) {
    System.out.println(fruit);
}
```
So I encourage you to use the `forEach()` method for iterating a collection in a way that helps you focus on your code, not on the iteration.

## 8. Overriding equals() and hashCode() properly
You must override `hashCode()` in every class that overrides `equals()`. Failure to do so will result in a violation of the general contract for `Object.hashCode()`, which will prevent your class from functioning properly in conjunction with all hash-based collections, including `HashMap, HashSet, and Hashtable`.

## 9. Implementing the Comparable interface properly
Remember to have your custom types implemented the `Comparable` interface properly when their elements are added to collections that sort elements by natural ordering, such as `TreeSet` and `TreeMap`. It also helps to sort elements in a list collection based on the natural ordering of the elements.

## 10. Using Arrays and Collections utility classes
Be aware that the Java Collections Framework provides two utility classes named `Arrays` and `Collections` which give us many useful functionalities. For example, the `Arrays.asList()` method returns a list collection containing the given elements, as you can see I used this method in many examples:
```java
List<String> listFruits = Arrays.asList("Apple", "Banana", "Orange");
List<Integer> listIntegers = Arrays.asList(1, 2, 3, 4, 5, 6);
List<Double> listDoubles = Arrays.asList(0.1, 1.2, 2.3, 3.4);
```
And the Collections class provides various useful methods for **searching, sorting, modifying** elements in a collection (almost on lists). Therefore, remember to look at these two utility classes for reusable methods, before looking for other libraries or writing your own code.

## 11. Prefer concurrent collections over synchronized wrappers
When you have to use collections in multi-threaded applications, consider using concurrent collections in the `java.util.concurrent` package instead of using the synchronized collections generated by the `Collections.synchronizedXXX()` methods. 

It’s because the concurrent collections are designed to provide maximum performance in concurrent applications, by implementing different synchronization mechanisms like copy-on-write, compare-and-swap and special locks. The following list shows you how to choose some concurrent collections (on the right) which are equivalent to the normal ones (on the left):
```
- HashMap -> ConcurrentHashMap

- ArrayList -> CopyOnWriteArrayList

- TreeMap -> ConcurrentSkipListMap

- PriorityQueue -> PriorityBlockingQueue
```