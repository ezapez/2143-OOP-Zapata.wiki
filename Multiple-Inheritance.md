## Multiple Inheritance
>  allows a class to get other classes members. It a main feature in c++ they must be place in order for it to work. 


***
![example image](https://media.geeksforgeeks.org/wp-content/cdn-uploads/table-class.png)

***

```cpp
#include<iostream>
using namespace std;
  
class A
{
public:
  A()  { cout << "A's constructor called" << endl; }
};
  
class B
{
public:
  B()  { cout << "B's constructor called" << endl; }
};
  
class C: public B, public A  // Note the order
{
public:
  C()  { cout << "C's constructor called" << endl; }
};
  
int main()
{
    C c;
    return 0;
}

```

[Source](https://www.geeksforgeeks.org/multiple-inheritance-in-c/)