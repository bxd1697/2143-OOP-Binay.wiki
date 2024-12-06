## Definition:
The Builder Pattern is a creational design pattern that simplifies object creation by separating the construction process into distinct steps. It is used for constructing complex objects step-by-step.

## Benefits:

	•	Simplifies creation of complex objects.
	•	Improves code readability and modularity.
```.cpp
class Car {
    string engine;
    string body;
public:
    Car(string e, string b) : engine(e), body(b) {}
    void show() { cout << "Engine: " << engine << ", Body: " << body; }
};

class CarBuilder {
    string engine;
    string body;
public:
    CarBuilder& setEngine(string e) { engine = e; return *this; }
    CarBuilder& setBody(string b) { body = b; return *this; }
    Car build() { return Car(engine, body); }
};