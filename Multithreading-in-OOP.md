## Definition:
Multithreading is the process of executing multiple threads concurrently to maximize CPU utilization. In OOP, multithreading enables objects to run tasks in parallel.

## Benefits:
	•	Improves application responsiveness.
	•	Optimizes resource usage by performing multiple operations simultaneously.
```.cpp
#include <iostream>
#include <thread>
using namespace std;

void task1() { cout << "Task 1 running\n"; }
void task2() { cout << "Task 2 running\n"; }

int main() {
    thread t1(task1);
    thread t2(task2);

    t1.join();
    t2.join();
    return 0;
}
```