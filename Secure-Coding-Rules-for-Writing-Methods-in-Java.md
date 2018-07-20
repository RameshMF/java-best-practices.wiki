## Secure Coding Standard Rules

1. Return an empty array or collection instead of a null value for methods that return an array or collection

1. Validate user input to catch adverse conditions very early in request processing

1. Never use assertions to validate method arguments

1. Do not use deprecated or obsolete classes or methods

1. Methods that perform a security check must be declared private or final

1. Do not increase the accessibility of overridden or hidden methods

1. Preserve the equality contract when overriding the equals() method

1. Follow the general contract when implementing the compareTo() method

1. Ensure that keys used in comparison operations are immutable

## 1. Return an empty array or collection instead of a null value for methods that return an array or collection
Some APIs intentionally return a null reference to indicate that instances are unavailable. This practice can lead to denial-of-service vulnerabilities when the client code fails to explicitly handle the null return value case.

For methods that return a set of values using an array or collection, returning an empty array or collection is an excellent alternative to returning a null value, as most callers are better equipped to handle and empty set than a null value.

Let's understand how to apply this rule with code samples. Let's first define the problem and solution with code samples.
### Problematic Code Example
This problematic code example returns a null ArrayList when the size of the ArrayList is 0. The class _Inventory_ contains a `getStock()` method that constructs a list of items that have 0 inventory and returns the list of items to the caller. 
```java
class Inventory {
  private final Hashtable<String, Integer> items;
  public Inventory() {
    items = new Hashtable<String, Integer>();
  }
 
  public List<String> getStock() {
    List<String> stock = new ArrayList<String>();
    Enumeration itemKeys = items.keys();
    while (itemKeys.hasMoreElements()) {
      Object value = itemKeys.nextElement();
      if((items.get(value)) == 0) {        
        stock.add((String)value);   
      }
    }
     
    if(items.size() == 0) {
      return null;
    } else {
      return stock;
    }  
  }
}
 
public class Client {
  public static void main(String[] args) {
    Inventory inv = new Inventory(); 
    List<String> items = inv.getStock();
    System.out.println(items.size());
  }
}
```
When the size of this list is 0, a `null` value is returned with the assumption that the client will install the necessary checks. In this code example, the client lacks any null value check, causing a **NullPointerException** at runtime.

### Solution Code Example 1
Instead of returning a `null` value, this compliant solution simply returns the List, even when it is empty. 
```java
class Inventory {
  private final Hashtable<String, Integer> items;
  public Inventory() {
    items = new Hashtable<String, Integer>();
  }
 
  public List<String> getStock() {
    List<String> stock = new ArrayList<String>();
    Integer noOfItems; // Number of items left in the inventory
    Enumeration itemKeys = items.keys();
    while (itemKeys.hasMoreElements()) {
      Object value = itemKeys.nextElement();
         
      if((noOfItems = items.get(value)) == 0) {        
        stock.add((String)value);   
      }
    }  
    return stock; // Return list (possibly zero-length)
  }
}
 
public class Client {
  public static void main(String[] args) {
    Inventory inv = new Inventory(); 
    List<String> items = inv.getStock();
    System.out.println(items.size());
  }
}
```
### Solution Code Example 2
This solution code sample returns an explicit empty list, which is an equivalent, permissible technique.
```java
public List<String> getStock() {
  List<String> stock = new ArrayList<String>();
  Integer noOfItems; // Number of items left in the inventory
  Enumeration itemKeys = items.keys();
  while (itemKeys.hasMoreElements()) {
    Object value = itemKeys.nextElement();
         
    if((noOfItems = items.get(value)) == 0) {      
      stock.add((String)value); 
    }
  }
   
  if(l.isEmpty()) {
    return Collections.EMPTY_LIST; // Always zero-length
  } else {
    return stock; // Return list
  }
}
```
## 2. Validate user input to catch adverse conditions very early in request processing
Always validate user input in a very early stage, even before it reached to the actual controller. It will help you to minimize the exception handling code in your core application logic. It also helps you in making application consistent if there is some error in user input.
 
Validate method arguments to ensure that they fall within the bounds of the method's intended design. This practice ensures that operations on the method's parameters yield valid results. Failure to validate method arguments can result in incorrect calculations, runtime exceptions, violation of class invariants, and inconsistent object state.


Example:
```java
if(user.getEmail == null){
   throw new BadRequestException();
}

if(user.getAddress== null){
   throw new BadRequestException();
}

if(user == null){
     throw new UserNotFoundException(); 
}
```
## 3. Never use assertions to validate method arguments
Never use assertions to validate arguments of public methods. The Java Language Specification,states that

1. assertions should not be used for argument checking in public methods. Argument checking is typically part of the contract of a method, and this contract must be upheld whether assertions are enabled or disabled.

1. A secondary problem with using assertions for argument checking is that erroneous arguments should result in an appropriate run-time exception (such as _IllegalArgumentException, IndexOutOfBoundsException, or NullPointerException_). An assertion failure will not throw an appropriate exception.

## 4. Do not use deprecated or obsolete classes or methods

Never use deprecated fields, methods, or classes in new code. Java provides an _@deprecated_ annotation to indicate the deprecation of specific fields, methods, and classes. 

For example, many methods of java.util.Date, such as Date.getYear(), have been explicitly deprecated.


## 5. Methods that perform a security check must be declared _private or final_

Nonfinal member methods that perform security checks can be compromised when a malicious subclass overrides the methods and omits the checks. Consequently, such methods must be declared private or final to prevent overriding.

Let's understand how to apply this rule with code samples. Let's first define the problem and solution with code samples.

### Problematic Code Example
This problematic code example allows a subclass to override the _readSensitiveFile()_ method and omit the required security check:
```java
public void readSensitiveFile() {
  try {
    SecurityManager sm = System.getSecurityManager();
    if (sm != null) {  // Check for permission to read file
      sm.checkRead("/temp/tempFile");
    }
    // Access the file
  } catch (SecurityException se) {
    // Log exception
  }
}
```
### Solution Code Sample 1
This solution code sample prevents overriding of the `readSensitiveFile()` method by declaring it final:
```java
public final void readSensitiveFile() {
  try {
    SecurityManager sm = System.getSecurityManager();
    if (sm != null) {  // Check for permission to read file
      sm.checkRead("/temp/tempFile");
    }
    // Access the file
  } catch (SecurityException se) {
    // Log exception
  }
}
```
### Solution Code Sample 2
This solution code sample prevents overriding of the `readSensitiveFile()` method by declaring it private:
```java
private void readSensitiveFile() {
  try {
    SecurityManager sm = System.getSecurityManager();
    if (sm != null) {  // Check for permission to read file
      sm.checkRead("/temp/tempFile");
    }
    // Access the file
  } catch (SecurityException se) {
    // Log exception
  }
}
```
## 6. Do not increase the accessibility of overridden or hidden methods
Increasing the accessibility of overridden or hidden methods permits a malicious subclass to offer wider access to the restricted method than was originally intended. Consequently, programs must override methods only when necessary and must declare methods final whenever possible to prevent malicious subclassing. When methods cannot be declared final, programs must refrain from increasing the accessibility of overridden methods.

Let's understand how to apply this rule with code samples. Let's first define the problem and solution with code samples.

### Problematic Code Example
This problematic code example demonstrates how a malicious subclass Sub can both override the _doLogic()_ method of the superclass and increase the accessibility of the overriding method. Any user of Sub can invoke the _doLogic_ method because the base class Super defines it to be protected, consequently allowing class Sub to increase the accessibility of _doLogic()_ by declaring its own version of the method to be public.
```java
class Super {
  protected void doLogic() {
    System.out.println("Super invoked");
  }
}
 
public class Sub extends Super {
  public void doLogic() {
    System.out.println("Sub invoked");
    // Do sensitive operations
  }
}
```
### Solution Code Sample
This solution code example declares the `doLogic()` method final to prevent malicious overriding:
```java
class Super {
  protected final void doLogic() { // Declare as final
    System.out.println("Super invoked");
    // Do sensitive operations
  }
}
```
## 7.Preserve the equality contract when overriding the equals() and hashcode() methods

The usage of hashCode and equals should follow: 
  1) Override hashCode if equals is overridden.

  2) These two methods must be overridden for elements of a Set since they are used to ensure that no duplicate object will be inserted in Set.

  3) These two methods must be overridden for any object that is used as the key of Map.

Example:
String can be used as the key of Map since String defines these two methods.

The general contract of hashCode is:

* Whenever it is invoked on the same object more than once during an execution of a Java application, the hashCode method must consistently return the same integer, provided no information used in equals comparisons on the object is modified. This integer need not remain consistent from one execution of an application to another execution of the same application.
* If two objects are equal according to the equals(Object) method, then calling the hashCode method on each of the two objects must produce the same integer result.
* It is not required that if two objects are unequal according to the equals(java.lang.Object) method, then calling the hashCode method on each of the two objects must produce distinct integer results. However, the programmer should be aware that producing distinct integer results for unequal objects may improve the performance of hash tables.

## 8. Follow the general contract when implementing the _compareTo()_ method

Choosing to implement the Comparable interface represents a commitment that the implementation of the compareTo() method adheres to the general contract for that method regarding how the method is to be called. Library classes such as TreeSet and TreeMap accept Comparable objects and use the associated compareTo() methods to sort the objects. However, a class that implements the compareTo() method in an unexpected way can cause undesirable results.
Read JavaDoc of [compareTo()](https://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html) for general contract.

## 9. Ensure that keys used in comparison operations are immutable
Objects that serve as keys in ordered sets and maps should be immutable. When some fields must be mutable, the equals(), hashCode(), and compareTo() methods must consider only immutable state when comparing objects. Violations of this rule can produce inconsistent orderings in collections. The documentation of java.util.Interface Set<E> and java.util.Interface Map<K,V> warns against this. For example, the documentation for the Interface Map states [API 2014]:

Let's understand how to apply this rule with code examples.

### Problematic Code Example
This problematic code example defines a mutable class Employee that consists of the fields name and salary, whose values can be changed using the setEmployeeName() and setSalary() method. The equals() method is overridden to provide a comparison facility by employee name.
```java
// Mutable class Employee
class Employee {
  private String name;
  private double salary;
 
  Employee(String empName, double empSalary) {
    this.name = empName;
    this.salary = empSalary;
  }
 
  public void setEmployeeName(String empName) {
    this.name = empName;
  }
 
  public void setSalary(double empSalary) {
    this.salary = empSalary;
  }
 
  @Override
  public boolean equals(Object o) {
    if (!(o instanceof Employee)) {
      return false;
    }
 
    Employee emp = (Employee)o;
    return emp.name.equals(name);
  }
 
  public int hashCode() {/* ... */}
 
}
 
// Client code
Map<Employee, Calendar> map =
  new ConcurrentHashMap<Employee, Calendar>();
// ...
```
Use of the Employee object as a key to the map is insecure because the properties of the object could change after an ordering has been established. For example, a client could modify the name field when the last name of an employee changes. As a result, clients would observe nondeterministic behavior.

### Solution Code Example
This compliant solution adds a final field employeeID that is immutable after initialization. The equals() method compares Employee objects on the basis of this field.
```java
// Mutable class Employee
class Employee {
  private String name;
  private double salary;
  private final long employeeID;  // Unique for each Employee
 
  Employee(String name, double salary, long empID) {
    this.name = name;
    this.salary = salary;
    this.employeeID = empID;
  }
 
  // ...
 
  @Override
  public boolean equals(Object o) {
    if (!(o instanceof Employee)) {
      return false;
    }
 
    Employee emp = (Employee)o;
    return emp.employeeID == employeeID;
  }
}
 
// Client code remains same
Map<Employee, Calendar> map =
  new ConcurrentHashMap<Employee, Calendar>();
// ...
```
The Employee class can now be safely used as a key for the map in the client code.



Must read other Rules on: https://wiki.sei.cmu.edu/confluence/pages/viewpage.action?pageId=88487336