## Rules

* Enable serialization compatibility during class evolution

* Do not deviate from the proper signatures of serialization methods

* Sign then seal objects before sending them outside a trust boundary

* Do not serialize unencrypted sensitive data

* Do not allow serialization and deserialization to bypass the security manager

* Do not serialize instances of inner classes

* Make defensive copies of private mutable components during deserialization

* Do not use the default serialized form for classes with implementation-defined invariants

* Minimize privileges before deserializing from a privileged context

* Do not invoke overridable methods from the readObject() method

* Avoid memory and resource leaks during serialization

* Prevent overwriting of externalizable objects

* Prevent deserialization of untrusted data

* Deserialization methods should not perform potentially dangerous operations

## Enable serialization compatibility during class evolution
Once an object of a particular class has been serialized, future refactoring of the class's code often becomes problematic. Specifically, existing serialized forms (encoded representations) become part of the object's published API and must be supported for an indefinite period. This can be troublesome from a security perspective; not only does it promote dead code, it also forces the provider to maintain a compatible codebase for the lifetime of their products.

Classes that implement **Serializable** without overriding its functionality are said to be using the default serialized form. 

### Noncompliant Code Example
This noncompliant code example implements a **GameWeapon** class with a **serializable** field called **numOfWeapons** and uses the default serialized form. Any changes to the internal representation of the class can break the existing serialized form.
```java
class GameWeapon implements Serializable {
  int numOfWeapons = 10;
         
  public String toString() {
    return String.valueOf(numOfWeapons);
  }
}
```
Because this class does not provide a serialVersionUID, the Java Virtual Machine (JVM) assigns it one using implementation-defined methods. If the class definition changes, the serialVersionUID is also likely to change. Consequently, the JVM will refuse to associate the serialized form of an object with the class definition when the version IDs are different.

### Compliant Solution (serialVersionUID)
In this solution, the class has an explicit serialVersionUID that contains a number unique to this version of the class. The JVM will make a good-faith effort to deserialize any serialized object with the same class name and version ID.
```java
class GameWeapon implements Serializable {
  private static final long serialVersionUID = 24L;
 
  int numOfWeapons = 10;
         
  public String toString() {
    return String.valueOf(numOfWeapons);
  }
}
```
## Do not deviate from the proper signatures of serialization methods
Classes that require special handling during object serialization and deserialization must implement special methods with exactly the following signatures [API 2014]:
```java
private void writeObject(java.io.ObjectOutputStream out)
    throws IOException;
private void readObject(java.io.ObjectInputStream in)
    throws IOException, ClassNotFoundException;
private void readObjectNoData()
    throws ObjectStreamException;
```

### Noncompliant Code Example (readObject(), writeObject())
This noncompliant code example shows a class Ser with a private constructor, indicating that code external to the class should be unable to create instances of it. The class implements java.io.Serializable and defines public readObject() and writeObject() methods. Consequently, untrusted code can obtain the reconstituted objects by using readObject() and can write to the stream by using writeObject().

public class Ser implements Serializable {
  private final long serialVersionUID = 123456789;
  private Ser() {
    // Initialize
  }
  public static void writeObject(final ObjectOutputStream stream)
    throws IOException {
    stream.defaultWriteObject();
  }
  public static void readObject(final ObjectInputStream stream)
      throws IOException, ClassNotFoundException {
    stream.defaultReadObject();
  }
}

Note that there are two things wrong with the signatures of writeObject() and readObject() in this Noncompliant Code Example: (1) the method is declared public instead of private, and (2) the method is declared static instead of non-static.  Since the method signatures do not exactly match the required signatures, the JVM will not detect the two methods, resulting in failure to use the custom serialized form.

### Compliant Solution (readObject(), writeObject())
This compliant solution declares the readObject() and writeObject() methods private and nonstatic to limit their accessibility:
```java
private void writeObject(final ObjectOutputStream stream)
    throws IOException {
  stream.defaultWriteObject();
}
 
private void readObject(final ObjectInputStream stream)
    throws IOException, ClassNotFoundException {
  stream.defaultReadObject();
}
```
Reducing the accessibility also prevents malicious overriding of the two methods.

### Noncompliant Code Example (readResolve(), writeReplace())
This noncompliant code example declares the readResolve() and writeReplace() methods as private:
```
class Extendable implements Serializable {
  private Object readResolve() {
    // ...
  }
 
  private Object writeReplace() {
    // ...
  }
}
```
### Noncompliant Code Example (readResolve(), writeReplace())
This noncompliant code example declares the readResolve() and writeReplace() methods as static:
```java
class Extendable implements Serializable {
  protected static Object readResolve() {
    // ...
  }
 
  protected static Object writeReplace() {
    // ...
  }
}
```
### Compliant Solution (readResolve(), writeReplace())
This compliant solution declares the two methods protected while eliminating the static keyword so that subclasses can inherit them:
```java
class Extendable implements Serializable {
  protected Object readResolve() {
    // ...
  }
 
  protected Object writeReplace() {
    // ...
  }
}
```
## Do not serialize unencrypted sensitive data
Although serialization allows an object's state to be saved as a sequence of bytes and then reconstituted at a later time, it provides no mechanism to protect the serialized data. An attacker who gains access to the serialized data can use it to discover sensitive information and to determine implementation details of the objects. An attacker can also modify the serialized data in an attempt to compromise the system when the malicious data is deserialized. Consequently, sensitive data that is serialized is potentially exposed, without regard to the access qualifiers (such as the private keyword) that were used in the original code. Moreover, the security manager cannot guarantee the integrity of the deserialized data.

Examples of sensitive data that should never be serialized include cryptographic keys, digital certificates, and classes that may hold references to sensitive data at the time of serialization.

This rule is meant to prevent the unintentional serialization of sensitive information. SER02-J. Sign then seal objects before sending them outside a trust boundary applies to the intentional serialization of sensitive information.

### Noncompliant Code Example
The data members of class Point are private. Assuming the coordinates are sensitive, their presence in the data stream would expose them to malicious tampering.
```java
public class Point implements Serializable {
  private double x;
  private double y;
 
  public Point(double x, double y) {
    this.x = x;
    this.y = y;
  }
 
  public Point() {
    // No-argument constructor
  }
}
 
public class Coordinates extends Point {
  public static void main(String[] args) {
    FileOutputStream fout = null;
    try {
      Point p = new Point(5, 2);
      fout = new FileOutputStream("point.ser");
      ObjectOutputStream oout = new ObjectOutputStream(fout);
      oout.writeObject(p);
    } catch (Throwable t) {
      // Forward to handler
    } finally {
      if (fout != null) {
        try {
          fout.close();
        } catch (IOException x) {
          // Handle error
        }
      }
    }
  }
}
```
In the absence of sensitive data, classes can be serialized by simply implementing the java.io.Serializable interface. By doing so, the class indicates that no security issues may result from the object's serialization. Note that any derived subclasses also inherit this interface and are consequently serializable. This approach is inappropriate for any class that contains sensitive data.

### Compliant Solution
When serializing a class that contains sensitive data, programs must ensure that sensitive data is omitted from the serialized form. This includes suppressing both serialization of data members that contain sensitive data and serialization of references to nonserializable or sensitive objects.

This compliant solution both avoids the possibility of incorrect serialization and protects sensitive data members from accidental serialization by declaring the relevant members as transient so that they are omitted from the list of fields to be serialized by the default serialization mechanism.
```java
public class Point implements Serializable {
 private transient double x; // Declared transient
 private transient double y; // Declared transient
 
 public Point(double x, double y) {
  this.x = x;
  this.y = y;
 }
 
 public Point() {
   // No-argument constructor
 }
}
 
public class Coordinates extends Point {
  public static void main(String[] args) {
    FileOutputStream fout = null;
    try {
      Point p = new Point(5,2);
      fout = new FileOutputStream("point.ser");
      ObjectOutputStream oout = new ObjectOutputStream(fout);
      oout.writeObject(p);
      oout.close();
    } catch (Exception e) {
      // Forward to handler
    } finally {
      if (fout != null) {
        try {
          fout.close();
        } catch (IOException x) {
          // Handle error
        }
      }
    }
  }
}
```
## Do not serialize instances of inner classes
"An inner class is a nested class that is not explicitly or implicitly declared static" . Serialization of inner classes (including local and anonymous classes) is error prone.  Do not serialize instances of inner classes.
Serialization of static member classes is permitted.

### Noncompliant Code Example


In this noncompliant code example, the fields contained within the outer class are serialized when the inner class is serialized:
```java
public class OuterSer implements Serializable {
  private int rank;
  class InnerSer implements Serializable {
    protected String name;
    // ...
  }
}
```
### Compliant Solution
The InnerSer class of this compliant solution deliberately fails to implement the Serializable interface:
```java
public class OuterSer implements Serializable {
  private int rank;
  class InnerSer {
    protected String name;
    // ...
  }
}
```
### Compliant Solution
If an inner and outer class must both be Serializable, the inner class can be declared static to prevent a serialized inner class from also serializing its outer class.
```java
public class OuterSer implements Serializable {
  private int rank;
  static class InnerSer implements Serializable {
    protected String name;
    // ...
  }
}
```

Read more rules on:https://wiki.sei.cmu.edu/confluence/pages/viewpage.action?pageId=88487787