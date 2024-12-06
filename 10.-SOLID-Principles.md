## Definition:
SOLID is an acronym for five design principles aimed at creating maintainable and scalable OOP systems:
		# S: Single Responsibility Principle (SRP) – Each class should have only one responsibility.
		# O: Open/Closed Principle – Classes should be open to extension but closed to modification.
		# L: Liskov Substitution Principle – Subtypes must be substitutable for their base types.
		# I: Interface Segregation Principle – No client should be forced to implement methods it doesn’t use.
		# D: Dependency Inversion Principle – Depend on abstractions, not concrete implementations.

## Benefits:
	•	Encourages modularity and flexibility.
	•	Reduces coupling and increases cohesion.
	•	Improves testability and maintainability.
```.cpp
class ReportGenerator {
public:
    void generateReport() { cout << "Generating report"; }
};

class ReportPrinter {
public:
    void printReport() { cout << "Printing report"; }
};
```