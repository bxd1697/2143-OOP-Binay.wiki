## Definition:

A Mixin is a class that provides methods to other classes through inheritance without being a parent class itself. It allows developers to add reusable functionalities to multiple unrelated classes without duplicating code.

## Benefits:

	•	Promotes code reuse without deep inheritance hierarchies.
	•	Allows combining behaviors from multiple sources.
```.cpp
class Logger {
public:
    void log(string message) { cout << "Log: " << message; }
};

class Application : public Logger {
public:
    void run() { log("Application is running"); }
};
```