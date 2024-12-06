## Definition:

Abstract classes are classes that cannot be instantiated and are often used to define common functionality for derived classes. An abstract class typically includes at least one pure virtual function.
Interfaces define a contract for classes to implement, ensuring consistent behavior across different types.

## Benefits:

	•	Enforces a consistent structure for derived classes.
	•	Facilitates polymorphism by enabling interaction through a common interface.
```.cpp
class Shape {
public:
    virtual void draw() = 0; // Pure virtual function
};

class Circle : public Shape {
public:
    void draw() override { cout << "Drawing a Circle"; }
};
```