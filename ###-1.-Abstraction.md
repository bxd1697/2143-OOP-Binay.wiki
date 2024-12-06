

## Definition:
Abstraction in Object-Oriented Programming (OOP) is the concept of exposing only the relevant and essential details of an object while hiding its internal implementation. It simplifies the complexity of the system by focusing on “what an object does” rather than “how it does it.” This is achieved using abstract classes or interfaces, which define the structure of a class while leaving specific implementation details to be handled by derived classes.

Abstraction promotes modularity and flexibility, making systems easier to understand, maintain, and extend. It plays a key role in designing robust and scalable applications by separating the interface (visible behavior) from the implementation.

```.cpp
class Car {
public:
    virtual void drive() = 0; // Abstract method (pure virtual function)
};

class Sedan : public Car {
public:
    void drive() override { cout << "Driving a sedan"; }
};

class Truck : public Car {
public:
    void drive() override { cout << "Driving a truck"; }
};
```