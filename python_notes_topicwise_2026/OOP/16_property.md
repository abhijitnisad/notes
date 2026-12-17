# 16. `@property` 🔥 Core

## 16.1 What Is `@property`?

`@property` is a built-in Python decorator that allows a method to be accessed like an attribute.

It is commonly used to:

- Create getters.
- Create setters.
- Control attribute access.
- Validate values before updating an object's state.
- Hide implementation details while keeping a simple interface.

### Without `@property`

```python
class Student:

    def __init__(self, name):
        self._name = name

    def get_name(self):
        return self._name


student = Student("Abhijit")

print(student.get_name())
```

Output:

```text
Abhijit
```

Here, we must call `get_name()` like a normal method.

### With `@property`

```python
class Student:

    def __init__(self, name):
        self._name = name

    @property
    def name(self):
        return self._name


student = Student("Abhijit")

print(student.name)
```

Output:

```text
Abhijit
```

Notice the difference:

```python
student.name       # Property access
student.name()     # Not correct here
```

Even though `name` is defined as a method inside the class, `@property` allows us to access it without parentheses.

**Mental model:** `@property` makes a method behave like an attribute when accessed.

## 16.2 Getter — Reading an Attribute

A **getter** is a method used to retrieve an attribute's value.

In Python, `@property` creates a getter.

```python
class Student:l

    def __init__(self, name):
        self._name = name

    @property
    def name(self):
        return self._name


student = Student("Abhijit")

print(student.name)
```

Output:

```text
Abhijit
```

### Understand the code

1. `self._name` stores the actual value.
2. `@property` decorates the `name()` method.
3. `student.name` invokes the getter automatically.
4. `return self._name` gives the stored value.

The important distinction:

- `_name` → internal-use storage attribute.
- `name` → public property used to read the value.

## 16.3 Setter — Updating an Attribute

A **setter** is a method that controls how an attribute's value is updated.

Python provides the `@property_name.setter` decorator.

Example:

```python
class Student:

    def __init__(self, name):
        self._name = name

    @property
    def name(self):
        return self._name

    @name.setter
    def name(self, value):
        self._name = value


student = Student("Abhijit")

print(student.name)

student.name = "Rahul"

print(student.name)
```

Output:

```text
Abhijit
Rahul
```

### Understand the setter

```python
@name.setter
def name(self, value):
    self._name = value
```

- `@name.setter` registers this method as the setter for the `name` property.
- `value` receives the new value being assigned.
- `self._name = value` updates the internal attribute.

When you write:

```python
student.name = "Rahul"
```

Python automatically calls the setter.

Conceptually, this assignment invokes the setter with `"Rahul"` as its value.

**Important:** The getter and setter use the same property name, `name`, but the actual storage is `_name`.

## 16.4 Controlled Attribute Access

Now let's understand why properties are useful.

Suppose we have a student age.

Without a property:

```python
class Student:

    def __init__(self, age):
        self.age = age


student = Student(21)

student.age = -10

print(student.age)
```

Output:

```text
-10
```

The problem is that invalid data can enter the object.

We can use a property to control this.

```python
class Student:

    def __init__(self, age):
        self._age = age

    @property
    def age(self):
        return self._age

    @age.setter
    def age(self, value):
        if value < 0:
            raise ValueError("Age cannot be negative")

        self._age = value


student = Student(21)

print(student.age)

student.age = 22
print(student.age)

student.age = -10  # Raises ValueError
```

Now the property controls how the age is updated.

The setter validates the new value before changing the object's state.

**Remember:** The purpose of controlled access is not simply to hide data. It is to enforce rules whenever data is accessed or modified through the public interface.

## 16.5 Validation Through Properties

Let's take a more practical example: a bank account.

```python
class BankAccount:

    def __init__(self, balance):
        self.balance = balance

    @property
    def balance(self):
        return self._balance

    @balance.setter
    def balance(self, value):
        if value < 0:
            raise ValueError("Balance cannot be negative")

        self._balance = value


account = BankAccount(1000)

print(account.balance)

account.balance = 5000

print(account.balance)

account.balance = -500  # Raises ValueError
```

Output before the exception:

```text
1000
5000
```

### Important detail: Why `self.balance = balance` in `__init__()`?

Look at:

```python
def __init__(self, balance):
    self.balance = balance
```

Because `balance` is a property with a setter, assigning to `self.balance` invokes that setter.

The setter then stores the validated value in:

```python
self._balance = value
```

This ensures that initial values and later assignments go through the same validation logic.

### Important: Avoid infinite recursion

This is incorrect:

```python
@balance.setter
def balance(self, value):
    self.balance = value
```

Why?

1. `self.balance = value` invokes the setter.
2. The setter executes `self.balance = value` again.
3. This repeats indefinitely until Python raises `RecursionError`.

Use a separate storage attribute:

```python
self._balance = value
```

## 16.6 Read-Only Properties

A property can have a getter without a setter.

```python
class Circle:

    def __init__(self, radius):
        self._radius = radius

    @property
    def area(self):
        return 3.14159 * self._radius ** 2


circle = Circle(5)

print(circle.area)
```

Output:

```text
78.53975
```

Here, `area` is calculated whenever it is accessed.

You cannot normally assign to it:

```python
circle.area = 100
```

This raises an `AttributeError` because no setter exists.

A read-only property is useful for:

- Calculated values.
- Derived information.
- Values that should be exposed but not directly assigned through the public interface.

Note: A property without a setter prevents assignment through that property name. It does not make the underlying `_radius` storage truly private.

## 16.7 Getter vs Setter

| Getter                  | Setter                               |
| ----------------------- | ------------------------------------ |
| Reads an attribute      | Updates an attribute                 |
| Uses `@property`        | Uses `@property_name.setter`         |
| Usually returns a value | Usually validates and stores a value |
| Called when reading     | Called when assigning                |

Example:

```python
student.name       # Getter

student.name = "Aman"  # Setter
```

## 16.8 How Does `@property` Work Under the Hood?

This is useful for understanding Python more deeply.

Consider:

```python
class Student:

    def __init__(self, name):
        self._name = name

    @property
    def name(self):
        return self._name
```

When Python executes the class definition:

1. It creates the `name` function.
2. The `property` decorator receives that function.
3. It creates a property object.
4. That property object is stored in the class namespace under the name `name`.
5. When `student.name` is accessed, Python's descriptor mechanism invokes the property's getter.

Conceptually:

```python
@property
def name(self):
    return self._name
```

is similar to:

```python
def name(self):
    return self._name

name = property(name)
```

This is a simplified equivalent for understanding the getter.

### What is a descriptor?

A **descriptor** is an object that defines special methods such as `__get__()`, `__set__()`, or `__delete__()` to control attribute access.

Python's `property` is a built-in data descriptor.

You do not need to implement descriptors yourself at this stage. Just remember:

> `@property` works through Python's descriptor mechanism.

## 16.9 When Should You Use `@property`?

Use properties when:

1. You need validation during assignment.
2. You want to expose an internal attribute through a controlled interface.
3. You want a calculated value to look like an ordinary attribute.
4. You want to change internal implementation later without changing how users access the attribute.

For simple attributes that need no validation or special behavior, ordinary public attributes are perfectly fine.

## 16.10 Backend and GenAI Relevance

Suppose you are developing an API client and want to validate a timeout.

```python
class APIClient:

    def __init__(self, timeout):
        self.timeout = timeout

    @property
    def timeout(self):
        return self._timeout

    @timeout.setter
    def timeout(self, value):
        if value <= 0:
            raise ValueError("Timeout must be positive")

        self._timeout = value


client = APIClient(30)

print(client.timeout)

client.timeout = 60
```

This prevents invalid timeout values from being assigned through the public property interface.

The same pattern can be useful in backend configuration objects, service classes, and AI application settings.

## 16.11 Common Interview Questions

**Q1. What is `@property` in Python?**

`@property` is a built-in decorator that allows a method to be accessed like an attribute. It is commonly used to implement getters and controlled attribute access.

**Q2. What is a getter?**

A getter is a method that retrieves an attribute's value. In Python, it can be implemented using `@property`.

**Q3. What is a setter?**

A setter is a method that controls how an attribute is updated. It is defined using `@property_name.setter`.

**Q4. Why do we use `@property`?**

It allows us to validate values, control attribute access, calculate values dynamically, and hide implementation details behind a simple interface.

**Q5. Can a property be read-only?**

Yes. Define a getter using `@property` without defining a setter.

**Q6. What happens if we use `self.balance = value` inside the balance setter?**

It invokes the same setter again, causing infinite recursion. Use a separate storage attribute such as `self._balance`.

**Q7. Is `@property` related to encapsulation?**

Yes. It provides a controlled public interface for reading or updating an object's internal state.

## Final Mental Model

```text
student.name
     |
     v
  GETTER
     |
     v
self._name


student.name = "Rahul"
     |
     v
  SETTER
     |
     v
  VALIDATION
     |
     v
self._name = "Rahul"
```

**One-line interview answer:**

`@property` allows a method to behave like an attribute and provides controlled access to an object's data through getters and setters, including validation during assignment.

## Priority

| Concept                         | Priority           |
| ------------------------------- | ------------------ |
| What `@property` does           | 🔥 Core            |
| Getter                          | 🔥 Core            |
| Setter                          | 🔥 Core            |
| Controlled attribute access     | 🔥 Core            |
| Validation through properties   | 🔥 Core            |
| Read-only properties            | 🔥 Core            |
| Descriptor mechanism            | 🟡 Know & Move On  |
| Implementing custom descriptors | ⚪ Optional for Now |
