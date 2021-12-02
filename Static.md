## Static
> outside class its allocates space in a program. Only gets allocated once. Doesn't need to be called multiple times
> Inside the class Only need to be called once are shared by objects can not be inside a constructors 

```cpp

// C++ program to demonstrate 
// the use of static Static 
// variables in a Function
#include <iostream>
#include <string>
using namespace std;
  
void demo()
{ 
    // static variable
    static int count = 0;
    cout << count << " ";
      
    // value is updated and
    // will be carried to next
    // function calls
    count++;
}
  
int main()
{
    for (int i=0; i<5; i++)    
        demo();
    return 0;
}
```

[Source](https://www.geeksforgeeks.org/static-keyword-cpp/)