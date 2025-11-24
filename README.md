# PythonAssignment_03


# Answer 1:-
Method Overriding occurs in the context of inheritance and involves two classes: a parent class and a child class. Its primary goal is to change or specialize the implementation of a method that is inherited from the parent.
Scope: It requires two classes connected by inheritance.
Definition: The method in the child class must have the exact same name and signature (same number and type of parameters) as the method in the parent class.
Goal: To provide a specific implementation for a method that is already defined in the superclass.
Python Support: Python directly supports method overriding.

Method Overloading traditionally refers to defining multiple methods within the same class that share the same name but have different signatures (different number or types of parameters). The goal is to allow a single method name to perform different operations based on the arguments supplied.
Scope: It is achieved within a single class.
Definition: Multiple methods have the same name but different signatures (parameters).
Goal: To perform different operations using the same method name, depending on the arguments.
Python Support: Python does not directly support method overloading in the traditional sense. It is typically simulated using techniques like default arguments or variable arguments (*args, **kwargs) within a single method definition to handle various argument counts.

Example:-
Method Overriding:
class Animal:
    def speak(self):
        # Base implementation
        return "The animal makes a generic sound."

class Dog(Animal):
    # Method overriding: same name, same signature as in Animal
    def speak(self):
        # Specialized implementation for Dog
        return "Woof! Woof!"

- Create instances
generic_animal = Animal()
my_dog = Dog()

print(f"Animal: {generic_animal.speak()}")
print(f"Dog: {my_dog.speak()}")
- Output:
- Animal: The animal makes a generic sound.
- Dog: Woof! Woof!

Method Overloading:
class Calculator:
    # A single method 'add' handles 2 or 3 arguments
    def add(self, a, b, c=None):
        if c is not None:
            # Case 1: Three arguments provided
            return a + b + c
        else:
            # Case 2: Only two arguments provided
            return a + b

- Create instance
calc = Calculator()

- Call 1: Two arguments (simulates one 'add' method)
result_two = calc.add(5, 10)

- Call 2: Three arguments (simulates another 'add' method)
result_three = calc.add(5, 10, 15)

print(f"Result with two numbers: {result_two}")
print(f"Result with three numbers: {result_three}")
- Output:
- Result with two numbers: 15
- Result with three numbers: 30


# Answer 2:-
Role of the Constructor (__init__)
The primary role of the __init__ method is object initialization. When you create a new instance of a class, the following two steps happen:
Creation: The special method __new__ is called to allocate memory and create the object (instance) itself.
Initialization: The __init__ method is called immediately after the object is created. Its job is to:
Accept arguments (if any) passed during the object creation.
Assign values to the object's instance variables (attributes).
In simple terms, it sets up the initial state of the object.
Example: When you write person = Person("Alice", 30), the __init__ method ensures that the person object starts with a name of "Alice" and an age of 30.

Types of Constructors in Python
Unlike languages that strictly define multiple types of constructors (like default, parameterized, or copy), Python typically uses a single __init__ method and achieves the functionality of different types through its flexible arguments.
1. Default Constructor
A default constructor is one that accepts no arguments other than self. This is used to create an object with a predefined, uninitialized, or empty state.
Role: Sets instance attributes to fixed or default values.
2. Parameterized Constructor
A parameterized constructor accepts one or more arguments (in addition to self). This is the most common and useful type, as it allows you to initialize object attributes with specific, dynamic values at the time of creation.
Role: Initializes instance attributes with values passed during object creation.

Example:-
class Car:
    - This single __init__ method acts as both parameterized and default
    def __init__(self, brand="Generic", color="White"):
        self.brand = brand
        self.color = color
        print(f"A new {self.color} {self.brand} has been initialized.")

- --- 1. Parameterized Constructor Usage ---
- Providing arguments sets the specific state
car1 = Car("Toyota", "Red") 

- --- 2. Default Constructor Usage ---
- Not providing arguments uses the default values defined in __init__
car2 = Car() 
car3 = Car(brand="Ford") # Only override the brand, use default color
