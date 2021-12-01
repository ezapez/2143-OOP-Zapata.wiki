## Encapsulation
> Holds all the data together and the function that are using them 
> For example, a function needing data from another function can't directly access them, but 
> can request for that data from that function. Which can then be used by the first function. 

***

><img src= https://media.geeksforgeeks.org/wp-content/uploads/Encapsulation-in-C-1.jpg>


***
```
// c++ program to explain
// Encapsulation
  
#include<iostream>
using namespace std;
  
class Encapsulation
{
    private:
        // data hidden from outside world
        int x;
          
    public:
        // function to set value of 
        // variable x
        void set(int a)
        {
            x =a;
        }
          
        // function to return value of
        // variable x
        int get()
        {
            return x;
        }
};
```