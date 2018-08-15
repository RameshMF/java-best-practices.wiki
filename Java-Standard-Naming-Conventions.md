## Package Name
A package should be named in lowercase characters. There should be only one English word after each dot.

The prefix of a unique package name is always written in all-lowercase ASCII letters and should be one of the top-level domain names, like _com, edu, gov, mil, net, org_.

Example:
```java
package org.springframework.core.convert;
package org.hibernate.criterion;
package org.springframework.boot.actuate.audit;
package org.apache.tools.ant.dispatch;
```
Package naming convention used by Oracle for the Java core packages. The initial package name representing the domain name must be in lower case.
```java
package java.lang;
package java.util;
```
## Class Name
Class names should be nouns in UpperCamelCase (in mixed case with the first letter of each internal word capitalized).
Try to keep your class names simple and descriptive. Use whole words-avoid acronyms and abbreviations (unless the abbreviation is much more widely used than the long form, such as URL or HTML).

Example:
```java
class Employee
class Student
class EmployeeDao
class CompanyService
```
The class naming convention used by Oracle for the Java core packages.
```java
class String
class Color
class Button
class System
class Thread
class Character
class Compiler
class Number
```
## Interface Name
Interface name should start with an uppercase letter and be an adjective.
Example:
```java
Runnable
Remote
ActionListener
Appendable
AutoCloseable
CharSequence
Cloneable
Comparable
Readable
```
## Method Name
* Methods should be verbs, in mixed case with the first letter lowercase, with the first letter of each internal word capitalized (lowerCamelCase).
Example:
```java
getName()
computeTotalWidth()
actionPerformed()
main()
print()
println(),
```
## Variable Name (Parameter Name, Member Variable, and Local Variable)
* Variable name should start with lowercase letter.
* Parameter names, member variable names, and local variable names should be written in lowerCamelCase.
Example:
```java
firstName
orderNumber
lastName
phoneNo
id
counter
temp
```
## Constant Variable
Constant variable names should be written in upper characters separated by underscores. These names should be semantically complete and clear.
Example:
```java
RED, YELLOW, MAX_PRIORITY, MAX_STOCK_COUNT
```
## Abstract Class Name
I observed in many standard libraries, the naming conventions used for _Abstract_ class is class names must start with Abstract or Base prefix. This naming convention can vary from organization to organization.
Example:
```java
AbstractHibernateDao
AbstractCommonDao
AbstractBase
```
Let's take an example from Spring Framework.
Example:
```java
AbstractBean
AbstractBeanDefinition
AbstractUrlBasedView
AbstractIdentifiable
```

## Exception Class Name
I observed in many standard libraries, the naming conventions used for custom Exception Class is Exception class names must end with Exception suffix.
Example:
```java
TransactionException
SQLDataException
ResourceNotFountException
ResourceAlreadyExistException
```
The exception class naming convention used by Oracle for the Java core packages.
```java
ArithmeticException
ArrayIndexOutOfBoundsException
ArrayIndexOutOfBoundsException
ClassNotFoundException
CloneNotSupportedException
EnumConstantNotPresentException
Exception
IllegalAccessException
IllegalArgumentException
IllegalMonitorStateException
IllegalStateException
IllegalThreadStateException
IndexOutOfBoundsException
```

## Enum Class Members Name
Enum Class members should be spelled out in upper case words, separated by underlines.
Example:
```java
START,RUNNING,STOP,END,MAX_LENGTH,MIN_LENGTH,ERROR_RESPONSE
```
## Specific Naming Conventions(Good to know)
Apart from above java standard naming conventions, there are few more naming conventions would be followed in many standard libraries such as Spring, Apache, Hibernate etc.

Note that these naming conventions can be varied as per different libraries or organizations.

**1. The terms _get/set_ must be used where an attribute is accessed directly.**
```java
employee.getName();
employee.setName(name);

matrix.getElement(2, 4);
matrix.setElement(2, 4, value);
```

**2. _is_ prefix should be used for boolean variables and methods.**
```java
isSet, isVisible, isFinished, isFound, isOpen
```
This is the naming convention for boolean methods and variables used by Oracle for the Java core packages. Using the is prefix solves a common problem of choosing bad boolean names like status or flag. _isStatus_ or _isFlag_ simply doesn't fit, and the programmer is forced to chose more meaningful names.

Setter methods for boolean variables must have set prefix as in:
```java
  void setFound(boolean isFound);
```
There are a few alternatives to the is a prefix that fits better in some situations. These have, can and should prefixes:
```java
  boolean hasLicense();
  boolean canEvaluate();
  boolean shouldAbort = false;
```
**3. The term _compute_ can be used in methods where something is computed.**
```java
valueSet.computeAverage();
matrix.computeInverse()
```
Give the reader the immediate clue that this is a potential time consuming operation, and if used repeatedly, he might consider caching the result. Consistent use of the term enhances readability.

**4. The term _find_ can be used in methods where something is looked up.**
```java
vertex.findNearestVertex();
matrix.findSmallestElement();
node.findShortestPath(Node destinationNode);
```
Give the reader the immediate clue that this is a simple look up method with a minimum of computations involved. Consistent use of the term enhances readability.

**5. The term _initialize_ can be used where an object or a concept is established.**
```java
printer.initializeFontSet();
```

**6. The _Plural_ form can be used on names representing a collection of objects.**
```java
Collection<Point>  points;
int[]              values;
```
Enhances readability since the name gives the user an immediate clue of the type of the variable and the operations that can be performed on its elements.

**7. Associated constants (final variables) should be prefixed by a common type name.**
final int  COLOR_RED   = 1;
final int  COLOR_GREEN = 2;
final int  COLOR_BLUE  = 3;
This indicates that the constants belong together, and what concept the constants represents. An alternative to this approach is to put the constants inside an interface effectively prefixing their names with the name of the interface:

  interface Color
  {
    final int RED   = 1;
    final int GREEN = 2;
    final int BLUE  = 3;
  }

**8. Generic variables should have the same name as their type.**
Example:
```java
void setTopic(Topic topic) // NOT: void setTopic(Topic value)
                           // NOT: void setTopic(Topic aTopic)
                           // NOT: void setTopic(Topic t)

void connect(Database database) // NOT: void connect(Database db)
                                // NOT: void connect(Database oracleDB)
```
**9. The name of the object is implicit, and should be avoided in a method name.**
Example:
```java
line.getLength();   // NOT: line.getLineLength();
```


