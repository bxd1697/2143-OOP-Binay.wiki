## Definition:

Smart Pointers in C++ are objects that manage memory automatically. They ensure proper cleanup of dynamically allocated resources using RAII principles, avoiding common issues like memory leaks and dangling pointers.

## Benefits:

	•	Simplifies memory management.
	•	Avoids manual delete operations.
```.cpp
#include <memory>
int main() {
    std::unique_ptr<int> p = std::make_unique<int>(42);
    cout << *p; // Outputs: 42
    return 0;
}