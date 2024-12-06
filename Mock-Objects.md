## Definition:

A Mock Object is a simulated object that mimics the behavior of real objects in controlled ways during testing. It is used to test the interactions between objects without relying on the actual implementation.

## Benefits:

	•	Isolates the system under test from dependencies.
	•	Enables testing of edge cases and exceptional scenarios.
```.cpp
class Database {
public:
    virtual string fetchData() = 0;
};

class MockDatabase : public Database {
public:
    string fetchData() override { return "Mock Data"; }
};