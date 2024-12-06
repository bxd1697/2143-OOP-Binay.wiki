## Definition:
Memory management in OOP deals with the allocation, deallocation, and optimization of memory resources during program execution.
	•	Garbage Collection: Automatic memory management by reclaiming unused objects (common in Java, Python).
	•	Pointers: Variables that store memory addresses, commonly used in C++ for dynamic memory allocation.

## Benefits:
	•	Prevents memory leaks by freeing unused memory.
	•	Ensures efficient utilization of resources.

```.cpp
int* ptr = new int(10); // Dynamic memory allocation
cout << *ptr;           // Outputs: 10
delete ptr;             // Frees memory
```