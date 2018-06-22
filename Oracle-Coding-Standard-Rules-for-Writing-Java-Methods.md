* Validate method arguments

* Never use assertions to validate method arguments

* Do not use deprecated or obsolete classes or methods

* Methods that perform a security check must be declared private or final

* Do not increase the accessibility of overridden or hidden methods

* Ensure that constructors do not call overridable methods

* Do not invoke overridable methods in clone()

* Never declare a class method that hides a method declared in a superclass or superinterface

* Preserve the equality contract when overriding the equals() method

* Classes that define an equals() method must also define a hashCode() method

* Follow the general contract when implementing the compareTo() method

* Ensure that keys used in comparison operations are immutable

* Do not use finalizers

* Do not assume that reassigning method arguments modifies the calling environment

## Return an empty array or collection instead of a null value for methods that return an array or collection
Some APIs intentionally return a null reference to indicate that instances are unavailable. This practice can lead to denial-of-service vulnerabilities when the client code fails to explicitly handle the null return value case.

For methods that return a set of values using an array or collection, returning an empty array or collection is an excellent alternative to returning a null value, as most callers are better equipped to handle and empty set than a null value.

### Noncompliant Code Example
This noncompliant code example returns a null ArrayList when the size of the ArrayList is 0. The class Inventory contains a `getStock()` method that constructs a list of items that have 0 inventory and returns the list of items to the caller. 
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

### Compliant Solution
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
The client can handle this situation effectively without being interrupted by runtime exceptions. When returning arrays rather than collections, ensure that the client avoids attempts to access individual elements of a zero-length array. This prevents an **ArrayOutOfBoundsException** from being thrown.

### Compliant Solution
This compliant solution returns an explicit empty list, which is an equivalent, permissible technique.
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
// Class Client ...
### Applicability
Returning a null value rather than a zero-length array or collection may lead to denial-of-service vulnerabilities when the client code fails to handle null return values properly.

Automatic detection is straightforward; fixing the problem typically requires programmer intervention.

## Validate user input to catch adverse conditions very early in request processing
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
## Never use assertions to validate method arguments
Never use assertions to validate arguments of public methods. The Java Language Specification, §14.10, "The assert Statement" [JLS 2015], states that

assertions should not be used for argument checking in public methods. Argument checking is typically part of the contract of a method, and this contract must be upheld whether assertions are enabled or disabled.

A secondary problem with using assertions for argument checking is that erroneous arguments should result in an appropriate run-time exception (such as IllegalArgumentException, IndexOutOfBoundsException, or NullPointerException). An assertion failure will not throw an appropriate exception.

### Noncompliant Code Example
This noncompliant code example uses assertions to validate arguments of a public method:
```java
public static int getAbsAdd(int x, int y) {
  assert x != Integer.MIN_VALUE;
  assert y != Integer.MIN_VALUE;
  int absX = Math.abs(x);
  int absY = Math.abs(y);
  assert (absX <= Integer.MAX_VALUE - absY);
  return absX + absY;
}
```
The conditions checked by the assertions are reasonable. However, the validation code is not executed when assertions are disabled.

### Compliant Solution
This compliant solution validates the method arguments by ensuring that values passed to Math.abs() exclude Integer.MIN_VALUE and also by checking for integer overflow:
```java
public static int getAbsAdd(int x, int y) {
  if (x == Integer.MIN_VALUE || y == Integer.MIN_VALUE) {
    throw new IllegalArgumentException();
  }
  int absX = Math.abs(x);
  int absY = Math.abs(y);
  if (absX > Integer.MAX_VALUE - absY) {
    throw new IllegalArgumentException();
  }
  return absX + absY;
}

```
Alternatively, the addition could be performed using type long and the result of the addition stored in a local variable of type long. This alternate implementation would require a check to ensure that the resulting long can be represented in the range of the type int. Failure of this latter check would indicate that an int version of the addition would have overflowed.
## Methods that perform a security check must be declared private or final

Nonfinal member methods that perform security checks can be compromised when a malicious subclass overrides the methods and omits the checks. Consequently, such methods must be declared private or final to prevent overriding.

Noncompliant Code Example
This noncompliant code example allows a subclass to override the readSensitiveFile() method and omit the required security check:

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
### Compliant Solution
This compliant solution prevents overriding of the `readSensitiveFile()` method by declaring it final:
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
### Compliant Solution
This compliant solution prevents overriding of the `readSensitiveFile()` method by declaring it private:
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
## Do not increase the accessibility of overridden or hidden methods
Increasing the accessibility of overridden or hidden methods permits a malicious subclass to offer wider access to the restricted method than was originally intended. Consequently, programs must override methods only when necessary and must declare methods final whenever possible to prevent malicious subclassing. When methods cannot be declared final, programs must refrain from increasing the accessibility of overridden methods.
### Noncompliant Code Example
This noncompliant code example demonstrates how a malicious subclass Sub can both override the doLogic() method of the superclass and increase the accessibility of the overriding method. Any user of Sub can invoke the doLogic method because the base class Super defines it to be protected, consequently allowing class Sub to increase the accessibility of doLogic() by declaring its own version of the method to be public.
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
### Compliant Solution
This compliant solution declares the `doLogic()` method final to prevent malicious overriding:
```java
class Super {
  protected final void doLogic() { // Declare as final
    System.out.println("Super invoked");
    // Do sensitive operations
  }
}
```
## Preserve the equality contract when overriding the equals() method

## Classes that define an equals() method must also define a hashCode() method
Classes that override the `Object.equals()` method must also override the `Object.hashCode()` method. The **java.lang.Object** class requires that any two objects that compare equal using the `equals()` method must produce the same integer result when the `hashCode()` method is invoked on the objects.

The `equals()` method is used to determine logical equivalence between object instances. Consequently, the `hashCode()` method must return the same value for all equivalent objects. Failure to follow this contract is a common source of defects.

### Noncompliant Code Example
This noncompliant code example associates credit card numbers with strings using a HashMap and subsequently attempts to retrieve the string value associated with a credit card number. The expected retrieved value is 4111111111111111; the actual retrieved value is null.
```java
public final class CreditCard {
  private final int number;
 
  public CreditCard(int number) {
    this.number = number;
  }
 
  public boolean equals(Object o) {
    if (o == this) {
      return true;
    }
    if (!(o instanceof CreditCard)) {
      return false;
    }
    CreditCard cc = (CreditCard)o;
    return cc.number == number;
  }
 
  public static void main(String[] args) {
    Map<CreditCard, String> m = new HashMap<CreditCard, String>();
    m.put(new CreditCard(100), "4111111111111111");
    System.out.println(m.get(new CreditCard(100))); 
  }
```
The cause of this erroneous behavior is that the CreditCard class overrides the `equals()` method but fails to override the `hashCode()` method. Consequently, the default `hashCode()` method returns a different value for each object, even though the objects are logically equivalent; these differing values lead to examination of different buckets in the hash table, which prevents the `get()` method from finding the intended value.

### Compliant Solution
This compliant solution overrides the `hashCode()` method so that it generates the same value for any two instances that are considered to be equal by the `equals()` method.
```java
public final class CreditCard {
  private final int number;
   
  public CreditCard(int number) {
    this.number = number;
  }
 
  public boolean equals(Object o) {
    if (o == this) {
      return true;
    }
    if (!(o instanceof CreditCard)) {
      return false;
    }
    CreditCard cc = (CreditCard)o;
    return cc.number == number;
  }
 
  public int hashCode() {
    int result = 17;
    result = 31 * result + number;
    return result;
  }
 
  public static void main(String[] args) {
    Map<CreditCard, String> m = new HashMap<CreditCard, String>();
    m.put(new CreditCard(100), "4111111111111111");
    System.out.println(m.get(new CreditCard(100)));
  }
}
```
## Ensure that keys used in comparison operations are immutable
Objects that serve as keys in ordered sets and maps should be immutable. When some fields must be mutable, the equals(), hashCode(), and compareTo() methods must consider only immutable state when comparing objects. Violations of this rule can produce inconsistent orderings in collections. The documentation of java.util.Interface Set<E> and java.util.Interface Map<K,V> warns against this. For example, the documentation for the Interface Map states [API 2014]:

Note: great care must be exercised [when] mutable objects are used as map keys. The behavior of a map is not specified if the value of an object is changed in a manner that affects equals comparisons while the object is a key in the map. A special case of this prohibition is that it is not permissible for a map to contain itself as a key. While it is permissible for a map to contain itself as a value, extreme caution is advised: the equals and hashCode methods are no longer well defined on such a map.

### Noncompliant Code Example
This noncompliant code example defines a mutable class Employee that consists of the fields name and salary, whose values can be changed using the setEmployeeName() and setSalary() method. The equals() method is overridden to provide a comparison facility by employee name.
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

### Compliant Solution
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