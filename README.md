#include <iostream>
#include <fstream>
#include <vector>
#include <string>

using namespace std;

// Prompts the user to enter an animal name and returns it
string getAnimalName() {
    string target;
    cout << "Enter an animal name to search for: ";
    getline(cin, target);
    return target;
}

// Performs a linear search, counts comparisons, and prints the result
void linearSearch(const vector<string>& animals, const string& target) {
    int comparisons = 0;

    for (size_t i = 0; i < animals.size(); i++) {
        comparisons++;
        if (animals[i] == target) {
            cout << "I found " << target << " with a linear search at position "
                 << i + 1 << " after " << comparisons << " tries." << endl;
            return;
        }
    }

    cout << "I could not find " << target << ". I tried "
         << comparisons << " animals." << endl;
}

// Performs a binary search (assumes animals.txt is sorted alphabetically),
// counts comparisons, and prints the result
void binarySearch(const vector<string>& animals, const string& target) {
    int low = 0;
    int high = static_cast<int>(animals.size()) - 1;
    int comparisons = 0;

    while (low <= high) {
        int mid = low + (high - low) / 2;
        comparisons++;

        if (animals[mid] == target) {
            cout << "I found " << target << " with a binary search at position "
                 << mid + 1 << " after " << comparisons << " tries." << endl;
            return;
        } else if (animals[mid] < target) {
            low = mid + 1;
        } else {
            high = mid - 1;
        }
    }

    cout << "I could not find " << target << " with a binary search. I tried "
         << comparisons << " times." << endl;
}

int main() {
    // Note: The attachment at the bottom is named "animalsFIXED.txt" (or "animals.txt" in the prompt).
    // Update the filename below if needed to match your downloaded file!
    ifstream inputFile("animalsFIXED.txt");
    if (!inputFile) {
        inputFile.open("animals.txt");
    }

    if (!inputFile) {
        cout << "Error: Could not open animals.txt or animalsFIXED.txt" << endl;
        return 1;
    }

    vector<string> animals;
    string line;

    // 1. Read the file line-by-line into a vector (handles multi-word names like "Bald Eagle")
    while (getline(inputFile, line)) {
        // Trim trailing carriage return (\r) if the file uses Windows line endings
        if (!line.empty() && line.back() == '\r') {
            line.pop_back();
        }
        if (!line.empty()) {
            animals.push_back(line);
        }
    }
    inputFile.close();

    // 2. Prompt user for the animal name
    string target = getAnimalName();

    // 3 & 4. Perform both searches and display comparison counts
    linearSearch(animals, target);
    binarySearch(animals, target);

    return 0;
}
