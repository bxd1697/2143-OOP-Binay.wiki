## Definition:
Exception handling in OOP provides mechanisms to handle runtime errors gracefully. It uses constructs like try, catch, and throw to manage exceptions and prevent abrupt program termination.

# Benefits:
	•	Enhances robustness by handling unexpected situations.
	•	Improves user experience with meaningful error messages.
```.cpp
try {
    int a = 10, b = 0;
    if (b == 0) throw "Division by zero!";
    cout << a / b;
} catch (const char* msg) {
    cout << "Error: " << msg;
}
```