### "Optional" should not be used for parameters

The Java language authors have been quite frank that Optional was intended for use only as a return type, as a way to convey that a method may or may not return a value.

And for that, it's valuable but using Optional on the input side increases the work you have to do in the method without really increasing the value. With an Optional parameter, you go from having 2 possible inputs: null and not-null, to three: null, non-null-without-value, and non-null-with-value. Add to that the fact that overloading has long been available to convey that some parameters are optional, and there's really no reason to have Optional parameters.

**Noncompliant Code Example**
```java
public String sayHello(Optional<String> name) {  // Noncompliant
  if (name == null || !name.isPresent()) {
    return "Hello World";
  } else {
    return "Hello " + name;
  }
}
```
Compliant Solution
```java
public String sayHello(String name) {
  if (name == null) {
    return "Hello World";
  } else {
    return "Hello " + name;
  }
}
```
### Use isPresent() method before calling get() method on Optional class
It’s important to check if there is a value before doing anything with it. Simply calling `get()` without checking `isPresent()` first is likely to lead to a null pointer at some point.

**Noncompliant Code Example**
public User getUserById(int id){
    Optional<User> user = userDao.getUserById(id);
 // further code here
    User u = user.get();
    if(u != null){
    }
}

**Compliant Solution**
There is probably a more elegant way
The **isPresent()** combined with **get()** certainly does the trick…
public User getUserById(int id){
    Optional<User> user = userDao.getUserById(id);
    User u = null;
    if(user.isPresent()){
        u = user.get();
    }
    // further code here
}

```java
Optional<User> user = userService.getUser(userId);
 if (user.isPresent()) {
  return ResponseEntity.ok().body(user.get());
 }
 return ResponseEntity.badRequest().build();
```
### Abstract classes without fields should be converted to interfaces

With Java 8's "default method" feature, any abstract class without direct or inherited field should be converted into an interface. However, this change may not be appropriate in libraries or other applications where the class is intended to be used as an API.

**Noncompliant Code Example**
```java
public abstract class Car {
  public abstract void start(Environment c);

  public void stop(Environment c) {
    c.freeze(this);
  }
}
```
**Compliant Solution**
```java
public interface Car {
  public void start(Environment c);

  public default void stop(Environment c) {
    c.freeze(this);
  }
}
```
### Types should be used in lambdas

Shared coding conventions allow teams to collaborate effectively. While types for lambda arguments are optional, specifying them anyway makes the code clearer and easier to read.

**Noncompliant Code Example**
```java
Arrays.sort(rosterAsArray,
    (a, b) -> {  // Noncompliant
        return a.getBirthday().compareTo(b.getBirthday());
    }
);
```
**Compliant Solution**
```java
Arrays.sort(rosterAsArray,
    (Person a, Person b) -> {
        return a.getBirthday().compareTo(b.getBirthday());
    }
);
```