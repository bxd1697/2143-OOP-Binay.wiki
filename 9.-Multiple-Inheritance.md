
## Definition:
Multiple inheritance allows a class to inherit from more than one base class. This is supported in C++ but not in languages like Java (due to complexity and the “diamond problem”).

For example, a HybridVehicle class might inherit properties from both Car and Boat.

## Benefits:
	•	Enables reusability from multiple parent classes.
	•	Supports complex hierarchies.

```.cpp
class Car {
public:
    void drive() { cout << "Driving a car"; }
};

class Boat {
public:
    void sail() { cout << "Sailing a boat"; }
};

class HybridVehicle : public Car, public Boat {};
```