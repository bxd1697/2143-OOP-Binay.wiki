## Definition:
Access modifiers in OOP define the visibility and accessibility of class members (attributes and methods). They control how and where these members can be accessed, ensuring data security and proper encapsulation.
	•	Public: Accessible from any part of the program.
	•	Private: Accessible only within the class it is declared in.
	•	Protected: Accessible within the class and by derived (inherited) classes.

## Benefits:
	•	Enforces encapsulation by protecting data.
	•	Prevents accidental modification of sensitive attributes.
	•	Supports inheritance hierarchies through controlled access.
```.cpp
class BankAccount {
private:
    double balance;

public:
    BankAccount() : balance(0.0) {}

    void deposit(double amount) { if (amount > 0) balance += amount; }
    double getBalance() { return balance; }
};
```

