## Definition:
Object relationships define how objects interact and depend on each other in OOP:
	•	**Association**: A “uses” relationship where objects are related but independent.
	•	**Aggregation**: A “has-a” relationship where one object contains another, but both can exist independently.
	•	**Composition**: A “strong has-a” relationship where one object owns another and controls its lifecycle.

## Benefits:
	•	Clarifies how objects collaborate.
	•	Helps in building robust and scalable systems.
```.cpp
class Engine {};
class Wheel {};

class Car {
    Engine engine;  // Composition
    Wheel* wheels;  // Aggregation
public:
    Car() { wheels = new Wheel[4]; } // Composition
    ~Car() { delete[] wheels; }      // Lifecycle controlled
};
```