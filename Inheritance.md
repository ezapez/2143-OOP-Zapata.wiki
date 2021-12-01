## Inheritance
> The most important aspect of OOP, inheritance is used to reduce duplications of methods that the classes will be using. 
> For example, if we have three classes that are similar and each have the same methods within them. We would want to reduce this to lessen any type of error or confusion so we use inheritance to write one class that will house the methods the other classes will be using.

><img src= https://media.geeksforgeeks.org/wp-content/uploads/inheritance2.png>



```
// C++ program to demonstrate implementation
// of Inheritance
  
#include <iostream>
using namespace std;
 
//Base class
class Parent
{
    public:
      int id_p;
};
  
// Sub class inheriting from Base Class(Parent)
class Child : public Parent
{
    public:
      int id_c;
};
 
//main function
int main()
   {
      
        Child obj1;
          
        // An object of class child has all data members
        // and member functions of class parent
        obj1.id_c = 7;
        obj1.id_p = 91;
        cout << "Child id is " <<  obj1.id_c << endl;
        cout << "Parent id is " <<  obj1.id_p << endl;
         
        return 0;
   }

```
[Source](https://www.geeksforgeeks.org/inheritance-in-c/)