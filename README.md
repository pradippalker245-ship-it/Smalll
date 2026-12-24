# Smalll
My c++ language daily practice 
#include <iostream>
using namespace std;

class Student
{
public:
    int marks;

    void display()
    {
        cout << marks;
    }
};

int main()
{
    Student s1;
    s1.marks = 80;
    s1.display();

    return 0;
}
