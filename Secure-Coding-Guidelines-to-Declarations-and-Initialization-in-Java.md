## 1. Do not declare more than one variable per declaration
Declaring multiple variables in a single declaration could cause confusion about the types of variables and their initial values. In particular, do not declare any of the following in a single declaration:
* Variables of different types
* A mixture of initialized and uninitialized variables
In general, you should declare each variable on its own line with an explanatory comment regarding its role. While not required for conformance with this guideline, this practice is also recommended in the Code Conventions for the Java Programming Language, §6.1, "Number Per Line" [Conventions 2009].

This guideline applies to

* Local variable declaration statements
* Field declarations
* Field (constant) declarations 

Let's understand how to apply this guideline with examples. We will show problematic and solution code examples.
### Problematic Code Example 1

This noncompliant code example might lead a programmer or reviewer to mistakenly believe that both i and j are initialized to 1. In fact, only j is initialized, while i remains uninitialized:
```java
int i, j = 1;
```
### Solution Code Example (Initialization)
In this solution code example, it is readily apparent that both i and j are initialized to 1:
```java
int i = 1;  // Purpose of i...
int j = 1;  // Purpose of j...
```
In this solution code example, it is readily apparent that both i and j are initialized to 1:
```java
int i = 1, j = 1;
```
Declaring each variable on a separate line is the preferred method. However, multiple variables on one line are acceptable when they are trivial temporary variables such as array indices.

### Problematic Code Example 2 (Different Types)
In this problematic code example, the programmer declares multiple variables, including an array, on the same line. All instances of the type T have access to methods of the Object class. However, it is easy to forget that arrays require special treatment when some of these methods are overridden.
```java
public class Example<T> {
  private T a, b, c[], d;
 
  public Example(T in) {
    a = in;
    b = in;
    c = (T[]) new Object[10];
    d = in;
  }
}
```
When an Object method, such as toString(), is overridden, a programmer could accidentally provide an implementation for type T that fails to consider that c is an array of T rather than a reference to an object of type T.
```java
public String toString() {
  return a.toString() + b.toString() +
         c.toString() + d.toString();
}
```
However, the programmer's intent could have been to invoke _toString()_ on each individual element of the array c.
```java
// Correct functional implementation
public String toString(){
  String s = a.toString() + b.toString();
  for (int i = 0; i < c.length; i++){
    s += c[i].toString();
  }
  s += d.toString();
  return s;
}
```
### Solution Code (Different Types)
This solution code places each declaration on its own line and uses the preferred notation for array declaration:
```java
public class Example<T> {
  private T a;   // Purpose of a...
  private T b;   // Purpose of b...
  private T[] c; // Purpose of c[]...
  private T d;   // Purpose of d...
 
  public Example(T in){
    a = in;
    b = in;
    c = (T[]) new Object[10];
    d = in;
  }
}
```
### Applicability
1. Declaration of multiple variables per line can reduce code readability and lead to programmer confusion.

1. When more than one variable is declared in a single declaration, ensure that both the type and the initial value of each variable are self-evident.

1. Declarations of loop indices should be included within a for statement even when this results in variable declarations that lack a comment about the purpose of the variable:
```java
public class Example {
  void function() {
    int mx = 100; // Some max value
 
    for (int i = 0; i < mx; ++i ) {
      /* ... */
    }
 
  }
}
```
Such declarations are not required to be in a separate line, and the explanatory comment may be omitted.

## 2. Minimize the scope of variables
Scope minimization helps developers gives few benifits
- avoid common programming errors
- improves code readability by connecting the declaration and actual use of a variable
- improves maintainability because unused variables are more easily detected and removed
- It may also allow objects to be recovered by the garbage collector more quickly

Let's understand how to apply this guideline with examples. We will show problematic and solution code examples.
### Problematic Code Example 1
This problematic code example shows a variable that is declared outside the for loop. 
```java
public class Scope {
  public static void main(String[] args) {
    int i = 0;
    for (i = 0; i < 10; i++) {
      // Do operations
    }
  }
}
```

### Solution Code Example
Minimize the scope of variables where possible. For example, declare loop indices within the for statement:
```java
public class Scope {
  public static void main(String[] args) {
    for (int i = 0; i < 10; i++) { // Contains declaration
      // Do operations
    }
  }
}
```
### Problematic Code Example 2
This problematic code example shows a variable count that is declared outside the counter method, although the variable is not used outside the counter method.
```java
public class Foo {
  private int count;
  private static final int MAX_COUNT = 10;
 
  public void counter() {
    count = 0;
    while (condition()) {
      /* ... */
      if (count++ > MAX_COUNT) {
        return;
      }
    }
  }
 
  private boolean condition() {/* ... *}
  // No other method references count
  // but several other methods reference MAX_COUNT
}
```
### Solution Code Example
In this solution code example, the count field is declared local to the counter() method:

public class Foo {
  private static final int MAX_COUNT = 10;
 
  public void counter() {
    int count = 0;
    while (condition()) {
      /* ... */
      if (count++ > MAX_COUNT) {
        return;
      }
    }
  }
  private boolean condition() {/* ... */}
  // No other method references count
  // but several other methods reference MAX_COUNT
}
### Applicability
* Detecting local variables that are declared in a larger scope than is required by the code as written is straightforward and can eliminate the possibility of false positives.

* Detecting multiple for statements that use the same index variable is straightforward; it produces false positives in the unusual case where the value of the index variable is intended to persist between loops.

## 3. Use meaningful symbolic constants to represent literal values in program logic
1. Declaring class variables with meaningfully named constants, setting their values to the desired literals, and referencing the constants instead of the literals throughout the program.
1. Constants should be declared as static and final.
1. constants should not be declared public and final if their values might change in future.

Let's understand how to apply this guideline with examples. We will show problematic and solution code examples.
### Solution Code Examples
In this solution code, a constant PI is declared and initialized to 3.14. Thereafter, it is referenced in the code whenever the value of π is needed.
```java
private static final double PI = 3.14;
 
double area(double radius) {
  return PI * radius * radius;
}
 
double volume(double radius) {
  return 4.0/3.0 * PI * radius * radius * radius;
}
 
double greatCircleCircumference(double radius) {
  return 2 * PI * radius;
}
```
One more example,
This solution code uses the identifier assigned to the constant value in the expression:
```java
private static final int BUFSIZE = 512;
// ...
public void shiftBlock(int nbytes) {
  int nblocks = 1 + (nbytes - 1) / BUFSIZE;
  // ...
}
```
## 4. Properly encode relationships in constant definitions
The definitions of constant expressions should be related exactly when the values they express are also related.

### Problematic Code Example 1
In this problematic code example, OUT_STR_LEN must always be exactly two greater than IN_STR_LEN. These definitions fail to reflect this requirement:
```java
public static final int IN_STR_LEN = 18;
public static final int OUT_STR_LEN = 20;
```
### Solution code Example
In this solution example, the relationship between the two values is represented in the definitions:
```java
public static final int IN_STR_LEN = 18;
public static final int OUT_STR_LEN = IN_STR_LEN + 2;
```
### Problematic Code Example 2
In this problematic code example, there appears to be an underlying relationship between the two constants where none exists:
```java
public static final int VOTING_AGE = 18;
public static final int ALCOHOL_AGE = VOTING_AGE + 3;
```
A programmer performing routine maintenance may modify the definition for VOTING_AGE but fail to recognize the resulting change in the definition for ALCOHOL_AGE.

### Solution code Example
In this solution solution, the definitions reflect the independence of the two constants:
```java
public static final int VOTING_AGE = 18;
public static final int ALCOHOL_AGE = 21;
```
## 5. Do not attach significance to the ordinal associated with an enum

Java language enumeration types have an ordinal() method that returns the numerical position of each enumeration constant in its class declaration.

### Problematic Code Example
This problematic code example declares enum _Hydrocarbon_ and uses its _ordinal()_ method to provide the result of the _getNumberOfCarbons()_ method:
```java
enum Hydrocarbon {
  METHANE, ETHANE, PROPANE, BUTANE, PENTANE,
  HEXANE, HEPTANE, OCTANE, NONANE, DECANE;
 
  public int getNumberOfCarbons() {
    return ordinal() + 1;
  }
}
```
Although this problematic code example behaves as expected, its maintenance is likely to be problematic. If the enum constants were reordered, the _getNumberOfCarbons()_ method would return incorrect values. Furthermore, adding an additional BENZENE constant to the model would break the invariant assumed by the _getNumberOfCarbons()_ method because benzene has six carbons, but the ordinal value 6 is already taken by HEXANE.

### Solution Code Example
In this solution code example, enum constants are explicitly associated with the corresponding integer values for the number of carbon atoms they contain:
```java
enum Hydrocarbon {
  METHANE(1), ETHANE(2), PROPANE(3), BUTANE(4), PENTANE(5),
  HEXANE(6), BENZENE(6), HEPTANE(7), OCTANE(8), NONANE(9),
  DECANE(10);
 
  private final int numberOfCarbons;
 
  Hydrocarbon(int carbons) { this.numberOfCarbons = carbons; }
 
  public int getNumberOfCarbons() {
    return numberOfCarbons;
  }
}
```
The _getNumberOfCarbons()_ method no longer uses the _ordinal()_ to discover the number of carbon atoms for each value. Different enum constants may be associated with the same value, as shown for HEXANE and BENZENE. Furthermore, this solution lacks any dependence on the order of the enumeration; the _getNumberOfCarbons()_ method would continue to work even if the enumeration were reordered.

## 6. Avoid ambiguous overloading of variable arity methods

The variable arity (varargs) feature was introduced in JDK v1.5.0 to support methods that accept a variable numbers of arguments.

Let's understand this how to apply guideline with examples.
### Problematic Code Example
In this problematic code example, overloading variable arity methods makes it unclear which definition of _displayBooleans()_ is invoked:
```java
class Varargs {
  private static void displayBooleans(boolean... bool) {
    System.out.print("Number of arguments: " + bool.length + ", Contents: ");
 
    for (boolean b : bool)
      System.out.print("[" + b + "]");
  }
  private static void displayBooleans(boolean bool1, boolean bool2) {
    System.out.println("Overloaded method invoked"); 
  }
  public static void main(String[] args) {
    displayBooleans(true, false);
  }
}
```
When run, this program outputs
```
Overloaded method invoked
```
because the nonvariable arity definition is more specific and consequently a better fit for the provided arguments. However, this complexity is best avoided.

### Solution Code Example
To avoid overloading variable arity methods, use distinct method names to ensure that the intended method is invoked, as shown in this compliant solution:
```java
class Varargs {
  private static void displayManyBooleans(boolean... bool) {
    System.out.print("Number of arguments: " + bool.length + ", Contents: ");
 
    for (boolean b : bool)
      System.out.print("[" + b + "]");
  }
  private static void displayTwoBooleans(boolean bool1, boolean bool2) {
    System.out.println("Overloaded method invoked"); 
    System.out.println("Contents: [" + bool1 + "], [" + bool2 + "]"); 
  }
  public static void main(String[] args) {
    displayManyBooleans(true, false);
  }
}
```
## 7. Do not apply public final to constants whose value might change in later releases

### Applicability
Below are the few rules when to apply this guideline and when not to apply.
1. Declaring a value that changes over the lifetime of the software as final may lead to unexpected results.

1. Every field declaration in the body of an interface is implicitly public, static, and final. It is permitted to redundantly specify any or all of these modifiers for such fields." Therefore, this guideline does not apply to fields defined in interfaces.

1. Constants declared using the enum type are permitted to violate this guideline.

1. Constants whose value never changes throughout the entire lifetime of the software may be declared as final. For instance, the JLS recommends that mathematical constants be declared final.

Let's understand how to apply this guideline with examples.

### Problematic Code Example
In this noncompliant code example, class Foo in Foo.java declares a field whose value represents the version of the software:
```java
class Foo {
  public static final int VERSION = 1;
  // ...
}
```
The field is subsequently accessed by class Bar from a separate compilation unit (Bar.java):
```java
class Bar {
  public static void main(String[] args) {
    System.out.println("You are using version " + Foo.VERSION);
  }
}
```
When compiled and run, the software correctly prints
```
You are using version 1
```
But if a developer were to change the value of VERSION to 2 by modifying Foo.java and subsequently recompile Foo.java while failing to recompile Bar.java, the software would incorrectly print
```
You are using version 1
```
Although recompiling Bar.java solves this problem, a better solution is available.

### Solution Code Example
Other than for true mathematical constants, we recommend that source code make very sparing use of class variables that are declared static and final. If the read-only nature of final is required, a better choice is to declare a private static variable and a suitable accessor method to get its value.

In this solution code example, the version field in Foo.java is declared private static and accessed by the _getVersion()_ method:
```java
class Foo {
  private static int version = 1;
  public static final int getVersion() {
    return version;
  }
 
  // ...
}
```
The Bar class in Bar.java is modified to invoke the getVersion() accessor method to retrieve the version field from Foo.java:
```java
class Bar {
  public static void main(String[] args) {
    System.out.println(
      "You are using version " + Foo.getVersion());
  }
}
```
In this solution, the private version value cannot be copied into the Bar class when it is compiled, consequently preventing the bug. Note that this transformation imposes little or no performance penalty because most just-in-time (JIT) code generators can inline the getVersion() method at runtime.

## 8. Do not use raw types
Mixing generically typed code with raw typed code is one common source of heap pollution. Prior to Java 5, all code used raw types. Allowing mixing enabled developers to preserve compatibility between non-generic legacy code and newer generic code. Using raw types with generic code causes most Java compilers to issue "unchecked" warnings but still compile the code.

Let's understand how to apply this guideline with examples.

### Problematic Code Example
This noncompliant code example compiles but results in heap pollution.  The compiler produces an unchecked warning because a raw argument (the obj parameter in the addToList() method) is passed to the List.add() method. 
```java
class ListUtility {
  private static void addToList(List list, Object obj) {
    list.add(obj); // unchecked warning
  }
 
  public static void main(String[] args) {
    List<String> list = new ArrayList<String> ();
    addToList(list, 42);
    System.out.println(list.get(0));  // throws ClassCastException
  }
}
```
Heap pollution is possible in this case because the parameterized type information is discarded prior to execution.  The call to addToList(list, 42) succeeds in adding an integer to list although it is of type List<String>.  This Java runtime does not throw a _ClassCastException_ until the value is read and has an invalid type (an int rather than a String). In other words, the code throws an exception some time after the execution of the operation that actually caused the error, complicating debugging.

### Solution Code Example (Parameterized Collection)
This solution code example enforces type safety by changing the _addToList()_ method signature to enforce proper type checking.
```java
class ListUtility {
  private static void addToList(List<String> list, String str) {
    list.add(str);     // No warning generated
  }
 
  public static void main(String[] args) {
    List<String> list = new ArrayList<String> ();
    addToList(list, "42");
    System.out.println(list.get(0));
  }
}
```
## Reference

https://wiki.sei.cmu.edu/confluence/pages/viewpage.action?pageId=88487329