https://petroware.no/javastyle.html

## 3.1 General Naming Conventions
### 2. Names representing packages should be in all lower case.
```
mypackage, com.company.application.ui
```
Package naming convention used by Oracle for the Java core packages. The initial package name representing the domain name must be in lower case.
### 3. Names representing types must be nouns and written in mixed case starting with upper case.
```
Line, AudioSystem
```
Common practice in the Java development community and also the type naming convention used by Oracle for the Java core packages.
### 4. Variable names must be in mixed case starting with lower case.
```
line, audioSystem
```
Common practice in the Java development community and also the naming convention for variables used by Oracle for the Java core packages. Makes variables easy to distinguish from types, and effectively resolves potential naming collision as in the declaration Line line;
### 5. Names representing constants (final variables) must be all uppercase using underscore to separate words.
```
MAX_ITERATIONS, COLOR_RED
```
Common practice in the Java development community and also the naming convention used by Oracle for the Java core packages. 

In general, the use of such constants should be minimized.
### 6. Names representing methods must contain a verb and written in mixed case starting with lower case.
```
getName(), computeTotalWidth()
```
Common practice in the Java development community and also the naming convention used by Oracle for the Java core packages. This is identical to variable names, but methods in Java are already distinguishable from variables by their specific form.
### 7. Abbreviations and acronyms should not be uppercase when used as name.
```
exportHtmlSource(); // NOT: exportHTMLSource();
openDvdPlayer();    // NOT: openDVDPlayer();
```
Using all uppercase for the base name will give conflicts with the naming conventions given above. A variable of this type whould have to be named dVD, hTML etc. which obviously is not very readable. Another problem is illustrated in the examples above; When the name is connected to another, the readability is seriously reduced; The word following the acronym does not stand out as it should.
### 8. Private class variables should have underscore suffix.
```java
class Person
{
  private String name_;
  ...
}
```
Apart from its name and its type, the scope of a variable is its most important feature. Indicating class scope by using underscore makes it easy to distinguish class variables from local scratch variables. This is important because class variables are considered to have higher significance than method variables, and should be treated with special care by the programmer.
A side effect of the underscore naming convention is that it nicely resolves the problem of finding reasonable variable names for setter methods:
```java

  void setName(String name)
  {
    name_ = name;
  }
```
An issue is whether the underscore should be added as a prefix or as a suffix. Both practices are commonly used, but the latter is recommended because it seem to best preserve the readability of the name.

It should be noted that scope identification in variables have been a controversial issue for quite some time. It seems, though, that this practice now is gaining acceptance and that it is becoming more and more common as a convention in the professional development community.

### 9. Generic variables should have the same name as their type.
```java
void setTopic(Topic topic) // NOT: void setTopic(Topic value)
                           // NOT: void setTopic(Topic aTopic)
                           // NOT: void setTopic(Topic t)

void connect(Database database) // NOT: void connect(Database db)
                                // NOT: void connect(Database oracleDB)
```
Reduce complexity by reducing the number of terms and names used. Also makes it easy to deduce the type given a variable name only.
If for some reason this convention doesn't seem to fit it is a strong indication that the type name is badly chosen. 

Non-generic variables have a role. These variables can often be named by combining role and type:
```
  Point  startingPoint, centerPoint;
  Name   loginName;
```
### 10. All names should be written in English.
English is the preferred language for international development.

### 11. Variables with a large scope should have long names, variables with a small scope can have short names.
Scratch variables used for temporary storage or indices are best kept short. A programmer reading such variables should be able to assume that its value is not used outside a few lines of code. Common scratch variables for integers are i, j, k, m, n and for characters c and d.
### 12. The name of the object is implicit, and should be avoided in a method name.
```
line.getLength();   // NOT: line.getLineLength();
```
The latter might seem natural in the class declaration, but proves superfluous in use, as shown in the example.

## 3.2 Specific Naming Conventions
### 13. The terms get/set must be used where an attribute is accessed directly.
```java
employee.getName();
employee.setName(name);

matrix.getElement(2, 4);
matrix.setElement(2, 4, value);
```
Common practice in the Java community and the convention used by Oracle for the Java core packages.
### 14. is prefix should be used for boolean variables and methods.
```java
isSet, isVisible, isFinished, isFound, isOpen
```
This is the naming convention for boolean methods and variables used by Oracle for the Java core packages.
Using the is prefix solves a common problem of choosing bad boolean names like status or flag. isStatus or isFlag simply doesn't fit, and the programmer is forced to chose more meaningful names.

Setter methods for boolean variables must have set prefix as in:
```java
  void setFound(boolean isFound);
There are a few alternatives to the is prefix that fits better in some situations. These are has, can and should prefixes:

  boolean hasLicense();
  boolean canEvaluate();
  boolean shouldAbort = false;
```
### 15. The term compute can be used in methods where something is computed.
```java
valueSet.computeAverage();
matrix.computeInverse()
```
Give the reader the immediate clue that this is a potential time consuming operation, and if used repeatedly, he might consider caching the result. Consistent use of the term enhances readability.
### 16. The term find can be used in methods where something is looked up.
```java
vertex.findNearestVertex();
matrix.findSmallestElement();
node.findShortestPath(Node destinationNode);
```
Give the reader the immediate clue that this is a simple look up method with a minimum of computations involved. Consistent use of the term enhances readability.
### 17. The term initialize can be used where an object or a concept is established.
```java
printer.initializeFontSet();
```
The American initialize should be preferred over the English initialise. Abbreviation init must be avoided.
### 18. User interface components names should be suffixed by the element type.
```
widthScale, nameTextField, leftScrollbar, mainPanel, fileToggle, minLabel, printerDialog
```
Enhances readability since the name gives the user an immediate clue of the type of the variable and thereby the available resources of the object.
### 19. Plural form should be used on names representing a collection of objects.
```java
Collection<Point>  points;
int[]              values;
```
Enhances readability since the name gives the user an immediate clue of the type of the variable and the operations that can be performed on its elements.
### 20. n prefix should be used for variables representing a number of objects.
```
nPoints, nLines
```
The notation is taken from mathematics where it is an established convention for indicating a number of objects.
Note that Oracle use num prefix in the core Java packages for such variables. This is probably meant as an abbreviation of number of, but as it looks more like number it makes the variable name strange and misleading. If "number of" is the preferred phrase, numberOf prefix can be used instead of just n. num prefix must not be used.

### 21. No suffix should be used for variables representing an entity number.
```
tableNo, employeeNo
```
The notation is taken from mathematics where it is an established convention for indicating an entity number.
An elegant alternative is to prefix such variables with an i: iTable, iEmployee. This effectively makes them named iterators.

### 22. Iterator variables should be called i, j, k etc.
```java
for (Iterator i = points.iterator(); i.hasNext(); ) {
  :
}

for (int i = 0; i < nTables; i++) {
  :
}
```
The notation is taken from mathematics where it is an established convention for indicating iterators.
Variables named j, k etc. should be used for nested loops only.

### 23. Complement names must be used for complement entities.
```
get/set, add/remove, create/destroy, start/stop, insert/delete,
increment/decrement, old/new, begin/end, first/last, up/down, min/max,
next/previous, old/new, open/close, show/hide, suspend/resume, etc.
```
Reduce complexity by symmetry.
### 24. Abbreviations in names should be avoided.
```java
computeAverage();               // NOT: compAvg();
ActionEvent event;              // NOT: ActionEvent e;
catch (Exception exception) {   // NOT: catch (Exception e) {
```
There are two types of words to consider. First are the common words listed in a language dictionary. These must never be abbreviated. Never write:
```
cmd   instead of   command
comp  instead of   compute
cp    instead of   copy
e     instead of   exception
init  instead of   initialize
pt    instead of   point
etc.
```
Then there are domain specific phrases that are more naturally known through their acronym or abbreviations. These phrases should be kept abbreviated. Never write:
```
HypertextMarkupLanguage  instead of   html
CentralProcessingUnit    instead of   cpu
PriceEarningRatio        instead of   pe
etc.
```
### 25. Negated boolean variable names must be avoided.
```
bool isError; // NOT: isNoError
bool isFound; // NOT: isNotFound
```
The problem arise when the logical not operator is used and double negative arises. It is not immediately apparent what !isNotError means.
### 26. Associated constants (final variables) should be prefixed by a common type name.
```java
final int  COLOR_RED   = 1;
final int  COLOR_GREEN = 2;
final int  COLOR_BLUE  = 3;
```
This indicates that the constants belong together, and what concept the constants represents.
An alternative to this approach is to put the constants inside an interface effectively prefixing their names with the name of the interface:
```java
  interface Color
  {
    final int RED   = 1;
    final int GREEN = 2;
    final int BLUE  = 3;
  }
```
### 27. Exception classes should be suffixed with Exception.
```java
class AccessException extends Exception
{
  :
}
```
Exception classes are really not part of the main design of the program, and naming them like this makes them stand out relative to the other classes. This standard is followed by Oracle in the basic Java library.
### 28. Default interface implementations can be prefixed by Default.
```java
class DefaultTableCellRenderer
  implements TableCellRenderer
{
  :
}
```
It is not uncommon to create a simplistic class implementation of an interface providing default behaviour to the interface methods. The convention of prefixing these classes by Default has been adopted by Oracle for the JDK.
### 29. Singleton classes should return their sole instance through method getInstance.
```java
class UnitManager
{
  private final static UnitManager instance_ = new UnitManager();

  private UnitManager()
  {
    ...
  }

  public static UnitManager getInstance()  // NOT: get() or instance() or unitManager() etc.
  {
    return instance_;
  }
}
```
Common practice in the Java community though not consistently followed by Oracle in the JDK. The above layout is the preferred pattern.
### 30. Classes that creates instances on behalf of others (factories) can do so through method new[ClassName]
```java
class PointFactory
{
  public Point newPoint(...)
  {
    ...
  }
}
```
Indicates that the instance is created by new inside the factory method and that the construct is a controlled replacement of new Point().
### 31. Functions (methods returning an object) should be named after what they return and procedures (void methods) after what they do.
Increase readability. Makes it clear what the unit should do and especially all the things it is not supposed to do. This again makes it easier to keep the code clean of side effects.