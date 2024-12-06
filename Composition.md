## Definition:

Composition is a “has-a” relationship where one class contains instances of other classes as part of its attributes.

## Benefits:

	•	Promotes modularity by dividing functionality into smaller classes.
	•	Enables code reuse and a clear separation of responsibilities.
```.cpp
class Engine {
public:
    void start() { cout << "Engine started"; }
};

class Car {
    Engine engine; // Composition
public:
    void startCar() { engine.start(); }
};