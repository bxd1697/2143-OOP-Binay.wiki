## Definition:
**Serialization** converts an object into a format that can be stored or transmitted, while **Deserialization** reconstructs the object back into its original form.

## Benefits:

	•	Enables data persistence.
	•	Facilitates data exchange between systems.
```.cpp
#include <fstream>
class Data {
    int value;
public:
    Data(int v) : value(v) {}
    void serialize(const string& filename) {
        ofstream file(filename, ios::binary);
        file.write((char*)&value, sizeof(value));
        file.close();
    }
    void deserialize(const string& filename) {
        ifstream file(filename, ios::binary);
        file.read((char*)&value, sizeof(value));
        file.close();
    }
};