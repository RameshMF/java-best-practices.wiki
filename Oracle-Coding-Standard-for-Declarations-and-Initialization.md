Use visually distinct identifiers

Do not shadow or obscure identifiers in subscopes

Do not declare more than one variable per declaration

Minimize the scope of variables

Use meaningful symbolic constants to represent literal values in program logic

Properly encode relationships in constant definitions

Do not attach significance to the ordinal associated with an enum

Avoid ambiguous overloading of variable arity methods

Enable compile-time type checking of variable arity parameter types

Do not apply public final to constants whose value might change in later releases

Avoid cyclic dependencies between packages

Do not use raw types


## Do not shadow or obscure identifiers in subscopes
Reuse of identifier names in subscopes leads to obscuration or shadowing. Reused identifiers in the current scope can render those defined elsewhere inaccessible.
Noncompliant Code Example (Field Shadowing)
This noncompliant code example reuses the name of the val instance field in the scope of an instance method.
```java
class MyVector {
  private int val = 1;
  private void doLogic() {
    int val;
    //...  
  }
}
```
The resulting behavior can be classified as shadowing; the method variable renders the instance variable inaccessible within the scope of the method. For example, assigning to val from within the method does not affect the value of the instance variable, although assigning to this.val from within the method does.

### Compliant Solution (Field Shadowing)
This compliant solution eliminates shadowing by changing the name of the variable defined in the method scope from val to newValue:
```java
class MyVector {
  private int val = 1;
  private void doLogic() {
    int newValue;
    //...  
  }
}
```
### Noncompliant Code Example (Variable Shadowing)
This example is noncompliant because the variable i defined in the scope of the second for loop block shadows the definition of the instance variable i defined in the MyVector class:
```java
class MyVector {
  private int i = 0;
  private void doLogic() {
    for (i = 0; i < 10; i++) {/* ... */}
    for (int i = 0; i < 20; i++) {/* ... */}
  }
}
```
### Compliant Solution (Variable Shadowing)
In this compliant solution, the loop counter i is defined in the scope of each for loop block:
```java
class MyVector {
  private void doLogic() {
    for (int i = 0; i < 10; i++) {/* ... */}
    for (int i = 0; i < 20; i++) {/* ... */}
  }
}
```
### Applicability
Name reuse makes code more difficult to read and maintain, which can result in security weaknesses. An automated tool can easily detect reuse of identifiers in containing scopes.
## Do not declare more than one variable per declaration
Declaring multiple variables in a single declaration could cause confusion about the types of variables and their initial values. In particular, do not declare any of the following in a single declaration:

* Variables of different types
* A mixture of initialized and uninitialized variables
In general, you should declare each variable on its own line with an explanatory comment regarding its role. While not required for conformance with this guideline, this practice is also recommended in the Code Conventions for the Java Programming Language, §6.1, "Number Per Line" [Conventions 2009].

This guideline applies to

* Local variable declaration statements [JLS 2013, §14.4]
* Field declarations [JLS 2013, §8.3]
* Field (constant) declarations [JLS 2013, §9.3]
### Noncompliant Code Example (Initialization)
This noncompliant code example might lead a programmer or reviewer to mistakenly believe that both i and j are initialized to 1. In fact, only j is initialized, while i remains uninitialized:
```java
int i, j = 1;
```
### Compliant Solution (Initialization)
In this compliant solution, it is readily apparent that both i and j are initialized to 1:
```java
int i = 1;  // Purpose of i...
int j = 1;  // Purpose of j...
```
### Compliant Solution (Initialization)
In this compliant solution, it is readily apparent that both i and j are initialized to 1:
```java
int i = 1, j = 1;
```
Declaring each variable on a separate line is the preferred method. However, multiple variables on one line are acceptable when they are trivial temporary variables such as array indices.

### Noncompliant Code Example (Different Types)
In this noncompliant code example, the programmer declares multiple variables, including an array, on the same line. All instances of the type T have access to methods of the Object class. However, it is easy to forget that arrays require special treatment when some of these methods are overridden.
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
However, the programmer's intent could have been to invoke toString() on each individual element of the array c.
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
### Compliant Solution (Different Types)
This compliant solution places each declaration on its own line and uses the preferred notation for array declaration:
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
Declaration of multiple variables per line can reduce code readability and lead to programmer confusion.

When more than one variable is declared in a single declaration, ensure that both the type and the initial value of each variable are self-evident.

Declarations of loop indices should be included within a for statement even when this results in variable declarations that lack a comment about the purpose of the variable:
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

### Minimize the scope of variables

Scope minimization helps developers avoid common programming errors, improves code readability by connecting the declaration and actual use of a variable, and improves maintainability because unused variables are more easily detected and removed. It may also allow objects to be recovered by the garbage collector more quickly, and it prevents violations of DCL51-J. Do not shadow or obscure identifiers in subscopes.

### Noncompliant Code Example
This noncompliant code example shows a variable that is declared outside the for loop. 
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
This code is noncompliant because, even though variable i is not intentionally used outside the for loop, it is declared in method scope. One of the few scenarios where variable i would need to be declared in method scope is when the loop contains a break statement and the value of i must be inspected after conclusion of the loop.

### Compliant Solution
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
### Noncompliant Code Example
This noncompliant code example shows a variable count that is declared outside the counter method, although the variable is not used outside the counter method.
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
### Compliant Solution
In this compliant solution, the count field is declared local to the counter() method:
```java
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
```
### Applicability
Detecting local variables that are declared in a larger scope than is required by the code as written is straightforward and can eliminate the possibility of false positives.

Detecting multiple for statements that use the same index variable is straightforward; it produces false positives in the unusual case where the value of the index variable is intended to persist between loops.

Read more rules on:https://wiki.sei.cmu.edu/confluence/pages/viewpage.action?pageId=88487329