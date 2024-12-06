## Definition:
Polymorphism in OOP allows objects of different classes to be treated as objects of a common superclass. It enables the same function name to behave differently based on the object or data type.

Polymorphism is achieved in two forms:
	•	Compile-Time Polymorphism: Achieved through method overloading or operator overloading.
	•	Run-Time Polymorphism: Achieved through method overriding using virtual functions.

For example, a Shape object may call a draw() method, which behaves differently for Circle or Rectangle.

## Benefits:
	•	Increases code flexibility and reusability.
	•	Simplifies code by allowing consistent method calls.
```.cpp
class Shape {
public:
    virtual void draw() { cout << "Drawing a shape"; }
};

class Circle : public Shape {
public:
    void draw() override { cout << "Drawing a circle"; }
};

class Rectangle : public Shape {
public:
    void draw() override { cout << "Drawing a rectangle"; }
};
```
