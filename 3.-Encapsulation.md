## Definition:
Encapsulation is the process of bundling data (attributes) and methods (functions) that operate on the data within a single unit, typically a class. It restricts direct access to some of the object’s components and ensures controlled interaction through well-defined interfaces.

For example, a Person object encapsulates personal information, allowing access to the name and age only through getter and setter methods.

## Benefits:
	•	Enhances security by hiding internal object states.
	•	Improves maintainability by isolating code.
	•	Facilitates modularity by defining clear boundaries.
```.cpp
class Person {
private:
    string name;
    int age;

public:
    void setName(string n) { name = n; }
    string getName() { return name; }

    void setAge(int a) { age = (a > 0) ? a : 0; }
    int getAge() { return age; }
};
```