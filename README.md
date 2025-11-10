# PeerCorrectionWK9
#include <iostream>
using namespace std;

// Base class
class Animal {
public:
    void speak() {
        cout << "Animal speaks" << endl;
    }
};

// Derived class 1
class Dog : public Animal {
public:
    void speak() {
        cout << "Dog barks" << endl;
    }
};

// Derived class 2
class Cat : public Animal {
public:
    void speak() {
        cout << "Cat meows" << endl;
    }
};

int main() {
    Animal* myAnimal;

    // Create a Dog object using polymorphism
    myAnimal = new Dog();
    myAnimal->speak();

    // Create a Cat object and call its method
    Cat myCat;
    myCat.speak();

    return 0;
}
