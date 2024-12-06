## Definition:
A virtual function is a member function in a base class that can be overridden in a derived class. It enables run-time polymorphism by allowing a base class pointer to call derived class methods.

## Benefits:
	•	Supports dynamic binding.
	•	Promotes flexibility and extensibility.
```.cpp
class Shape {
public:
    virtual void draw() { cout << "Drawing shape"; }
};

class Circle : public Shape {
public:
    void draw() override { cout << "Drawing circle"; }
};
```