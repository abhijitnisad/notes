# 17. Polymorphism 🔥🔥 Core

## 17.1 What Is Polymorphism?

**Polymorphism** means "many forms."

In OOP, polymorphism allows different objects to respond to the same interface or method call in different ways.

For example:

- A Dog makes a barking sound.
- A Cat makes a meowing sound.
- A Cow makes a mooing sound.

All three objects can have the same method name, `sound()`, but each object provides different behavior.

### Python Example

```python
class Dog:

    def sound(self):
        print("Dog barks")


class Cat:

    def sound(self):
        print("Cat meows")


class Cow:

    def sound(self):
        print("Cow moos")


dog = Dog()
cat = Cat()
cow = Cow()

dog.sound()
cat.sound()
cow.sound()
```

Output:

```text
Dog barks
Cat meows
Cow moos
```

Notice:

- All three classes have a method named `sound()`.
- Each class implements it differently.
- The same method call produces different behavior depending on the object.

**Mental model:**

```text
       sound()
          |
    ┌─────┼─────┐
    |     |     |
   Dog   Cat   Cow
    |     |     |
  Bark  Meow   Moo
```

This is polymorphism.

## 17.2 Same Interface, Different Behavior

First understand two important terms:

**Interface:** The way we interact with an object, such as calling its methods.

**Implementation:** The actual code that performs the operation.

For example:

```python
dog.sound()
cat.sound()
```

Both objects provide the same interface:

```python
sound()
```

But their implementations are different.

This gives us a powerful advantage: code can interact with different objects without needing to know all their internal implementation details.

### A more useful example

```python
class CreditCardPayment:

    def pay(self, amount):
        print(f"Paid ₹{amount} using Credit Card")


class UpiPayment:

    def pay(self, amount):
        print(f"Paid ₹{amount} using UPI")


class CashPayment:

    def pay(self, amount):
        print(f"Paid ₹{amount} using Cash")


def process_payment(payment_method, amount):
    payment_method.pay(amount)


card = CreditCardPayment()
upi = UpiPayment()
cash = CashPayment()

process_payment(card, 1000)
process_payment(upi, 500)
process_payment(cash, 200)
```

Output:

```text
Paid ₹1000 using Credit Card
Paid ₹500 using UPI
Paid ₹200 using Cash
```

### Understand what happened

Look at this function:

```python
def process_payment(payment_method, amount):
    payment_method.pay(amount)
```

It does not need to know whether `payment_method` is a credit card, UPI, or cash object.

It only needs the object to provide a compatible `pay()` method.

This is a practical example of polymorphism.1

## 17.3 Method Overriding

**Method overriding** occurs when a child class provides its own implementation of a method already defined in its parent class.

You have studied overriding earlier. Now let's understand how it contributes to polymorphism.

```python
class Animal:

    def sound(self):
        print("Animal makes a sound")


class Dog(Animal):

    def sound(self):
        print("Dog barks")


class Cat(Animal):

    def sound(self):
        print("Cat meows")


dog = Dog()
cat = Cat()

dog.sound()
cat.sound()
```

Output:

```text
Dog barks
Cat meows
```

### How does it work?

1. `Animal` defines the `sound()` method.
2. `Dog` inherits from `Animal`.
3. `Dog` overrides the `sound()` method.
4. `Cat` also overrides the `sound()` method.
5. When `dog.sound()` is called, Python finds the implementation in `Dog`.
6. When `cat.sound()` is called, Python finds the implementation in `Cat`.

This is polymorphism through inheritance and method overriding.

### Polymorphism with a common function

```python
def make_sound(animal):
    animal.sound()


make_sound(Dog())
make_sound(Cat())
```

Output:

```text
Dog barks
Cat meows
```

The function remains the same, but the behavior changes according to the object passed to it.

**Important:** Method overriding is one way to achieve polymorphism. It is not the only way Python supports polymorphic behavior.

## 17.4 Duck Typing

Duck typing is another important form of polymorphism in Python.

The idea comes from the expression:

> If it walks like a duck and quacks like a duck, treat it like a duck.

In programming, this means:

**An object's suitability is determined by the operations it supports, rather than strictly by its class or inheritance relationship.**

Example:

```python
class Dog:

    def sound(self):
        print("Bark")


class Robot:

    def sound(self):
        print("Beep")


class Person:

    def sound(self):
        print("Hello")


def make_sound(obj):
    obj.sound()


make_sound(Dog())
make_sound(Robot())
make_sound(Person())
```

Output:

```text
Bark
Beep
Hello
```

Notice something important:

- `Dog` does not inherit from `Robot`.
- `Robot` does not inherit from `Person`.
- They are completely separate classes.
- All three provide a compatible `sound()` method.

The `make_sound()` function works with all three because it only needs the `sound()` behavior.

This is duck typing.

### How is duck typing different from inheritance?

**Inheritance-based polymorphism:**

```text
       Animal
       /    \
     Dog    Cat
```

Both classes inherit from a common parent.

**Duck typing:**

```text
Dog       Robot       Person
 |          |            |
sound()    sound()      sound()
  \          |           /
   \         |          /
       make_sound()
```

No common parent class is required.

## 17.5 Method Overriding vs Duck Typing

| Method Overriding                      | Duck Typing                                   |
| -------------------------------------- | --------------------------------------------- |
| Usually involves inheritance           | Does not require inheritance                  |
| Child redefines a parent method        | Different objects provide compatible behavior |
| Uses inheritance and method resolution | Uses the operations an object supports        |
| Example: `Dog(Animal)`                 | Example: `Dog`, `Robot`, `Person`             |

**Important:** These concepts are not mutually exclusive. An object can use method overriding and also participate in duck typing.

## 17.6 Python's Approach to Polymorphism

Python is dynamically typed and supports polymorphism without requiring every object to declare a common parent class.

Consider:

```python
class PDF:

    def read(self):
        print("Reading PDF")


class WordDocument:

    def read(self):
        print("Reading Word document")


class TextFile:

    def read(self):
        print("Reading text file")


def open_document(document):
    document.read()
```

All these objects can be passed to `open_document()`.

Python does not require them to inherit from a common `Document` class.

However, if an object does not provide the expected method, Python raises an `AttributeError` when that missing method is accessed.

For example:

```python
class Image:
    pass


open_document(Image())  # AttributeError
```

Duck typing does not mean that any object will work. It means the object must support the required operations.

## 17.7 Polymorphism in Backend and GenAI

This concept is especially useful when building applications that support multiple LLM providers.

Imagine an application that can use different AI models.

```python
class OpenAIProvider:

    def generate(self, prompt):
        return f"OpenAI response for: {prompt}"


class GeminiProvider:

    def generate(self, prompt):
        return f"Gemini response for: {prompt}"


class LocalLLMProvider:

    def generate(self, prompt):
        return f"Local LLM response for: {prompt}"


def get_response(provider, prompt):
    return provider.generate(prompt)


openai = OpenAIProvider()
gemini = GeminiProvider()
local = LocalLLMProvider()

print(get_response(openai, "Explain Python"))
print(get_response(gemini, "Explain Python"))
print(get_response(local, "Explain Python"))
```

Output:

```text
OpenAI response for: Explain Python
Gemini response for: Explain Python
Local LLM response for: Explain Python
```

### Why is this useful?

Suppose your application initially uses OpenAI.

Later, you want to switch to Gemini or a local LLM.

If all providers expose a compatible `generate()` method, the application can interact with them through the same interface.

Benefits:

- Easy provider switching.
- Less dependency on a specific implementation.
- Easier testing using fake providers.
- Cleaner application architecture.

In production applications, you would also define consistent input/output contracts, error handling, and possibly an abstract base class or protocol.

## 17.8 Common Interview Questions

**Q1. What is polymorphism?**

Polymorphism is an OOP concept that allows different objects to respond to the same interface or method call with different behaviors.

**Q2. What is method overriding?**

Method overriding occurs when a child class provides its own implementation of a method defined in its parent class.

**Q3. What is duck typing?**

Duck typing is Python's approach in which an object's suitability depends on the operations it supports rather than its specific class or inheritance relationship.

**Q4. Does polymorphism require inheritance in Python?**

No. Python supports polymorphism through duck typing, so unrelated classes can provide the same interface without sharing a parent class.

**Q5. What is the difference between method overriding and polymorphism?**

Method overriding is a technique in which a child class redefines a parent method. Polymorphism is the broader concept of allowing different objects to provide different behaviors through a common interface.

**Q6. Give a real-world example of polymorphism.**

Different payment methods such as UPI, credit cards, and cash can all provide a `pay()` method, while each performs payment differently.

**Q7. What happens if an object does not support the expected method?**

Python generally raises an `AttributeError` when the missing attribute or method is accessed.

## 17.9 Final Mental Model

```text
              POLYMORPHISM
                    |
          Same interface / method
                    |
          Different implementations
                    |
          ┌─────────┴──────────┐
          |                    |
    Inheritance-based      Duck Typing
          |                    |
    Method overriding     Coampatible behavior
          |                    |
    Parent / Child        Unrelated classes
```

**One-line interview answer:**

Polymorphism allows different objects to respond to the same interface with different behavior. Python supports it through method overriding and duck typing, without always requiring inheritance.

## Priority

| Concept                                      | Priority          |
| -------------------------------------------- | ----------------- |
| Meaning of polymorphism                      | 🔥🔥 Core         |
| Same interface, different behavior           | 🔥🔥 Core         |
| Method overriding                            | 🔥🔥 Core         |
| Duck typing                                  | 🔥🔥 Core         |
| Inheritance vs duck typing                   | 🔥 Core           |
| Backend and GenAI applications               | 🔥 Core           |
| Advanced type systems and dispatch internals | 🟡 Know & Move On |
